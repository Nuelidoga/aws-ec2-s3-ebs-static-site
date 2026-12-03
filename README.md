# Static Website on AWS: EC2 + S3 + EBS + IAM

A hands-on AWS project that chains four services together to host a static website, with two layers of backup and a tested restore.

- **S3** is the source of truth for the site files and the nightly backups.
- **An IAM role** lets the server read and write that one bucket with no access keys stored anywhere.
- **EC2** runs Apache and serves the site.
- **EBS** is a separate 2 GiB data disk where the website lives, so it survives reboots and can be snapshotted on its own.

Built in `eu-north-1` (Stockholm) with the AWS Console, CloudShell and the AWS CLI.

## Architecture

```mermaid
flowchart LR
    Dev["Developer<br/>(CloudShell)"] -->|"aws s3 sync"| S3[("S3 bucket<br/>s3-bucket-staticsite")]
    Visitor(("Visitor")) -->|"HTTP :80"| SG{{"Security group<br/>static-site-sg"}}
    SG --> Apache
    subgraph EC2["EC2 t3.micro · Amazon Linux 2023"]
        Apache["Apache httpd"]
        EBS[("EBS gp3 2 GiB<br/>XFS on /var/www/html")]
        Cron["cron · 02:00 UTC"]
        Apache --- EBS
    end
    Role["IAM role<br/>ec2-s3-site-role"] -.->|"temporary credentials"| EC2
    S3 -->|"pull site"| EC2
    Cron -->|"nightly backup"| S3
    EBS -.->|"snapshot"| Snap[("EBS snapshot")]
```

## How the pieces fit

| Service | Role in the project | Azure equivalent |
|---|---|---|
| S3 | Site files and dated backups | Blob Storage |
| IAM role + instance profile | Scoped S3 access for the server, no stored keys | Managed identity + RBAC |
| EC2 (t3.micro, Amazon Linux 2023) | Web server running Apache | Virtual machine |
| EBS (gp3, 2 GiB) | Dedicated data disk at `/var/www/html` | Managed disk |
| Security group | Firewall: HTTP open, SSH restricted | Network security group |
| EBS snapshot | Point-in-time copy of the data disk | Disk snapshot |
| cron | Schedules the nightly S3 backup | Automation / scheduled task |

## What I built

| Item | Value |
|---|---|
| Region | eu-north-1 (Stockholm) |
| Bucket | `s3-bucket-staticsite` (private, Block Public Access on) |
| IAM policy | `ec2-s3-site-policy`: `GetObject`, `PutObject`, `ListBucket` on this bucket only |
| IAM role | `ec2-s3-site-role` (trusted by `ec2.amazonaws.com`) with the policy above plus `AmazonSSMManagedInstanceCore` |
| Security group | `static-site-sg`: HTTP 80 from anywhere, SSH 22 |
| Instance | `static-site-server`, t3.micro, Amazon Linux 2023 |
| Volumes | 8 GiB root (OS) + 2 GiB gp3 data disk formatted XFS |

Bucket names are globally unique, so use your own name if you repeat this.

## Walkthrough

### 1. Create the bucket and upload the site

```bash
mkdir static-site && cd static-site
echo "<h1>Hello from EC2 + S3 + EBS</h1>" > index.html
cd ..
aws s3 sync ./static-site s3://s3-bucket-staticsite/site
aws s3 ls s3://s3-bucket-staticsite/site/
```

### 2. Create the IAM policy and role

Policy (`ec2-s3-site-policy`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::s3-bucket-staticsite",
      "arn:aws:s3:::s3-bucket-staticsite/*"
    ]
  }]
}
```

Create a role for the EC2 service (`ec2-s3-site-role`), attach this policy, and also attach `AmazonSSMManagedInstanceCore`.

### 3. Create the security group

`static-site-sg` with inbound HTTP (80) from `0.0.0.0/0` and SSH (22) restricted to my IP. Outbound left at the default (all traffic).

### 4. Launch EC2 with a second disk

Amazon Linux 2023, t3.micro, public IP enabled, `static-site-sg`, instance profile `ec2-s3-site-role`, and an added 2 GiB gp3 volume.

### 5. Format and mount the data disk

```bash
lsblk                                   # identify the empty 2G disk (nvme1n1 here)
sudo file -s /dev/nvme1n1               # "data" means it is blank
sudo mkfs -t xfs /dev/nvme1n1           # erases the disk: be sure of the name
sudo mkdir -p /var/www/html
sudo mount /dev/nvme1n1 /var/www/html

UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
echo "UUID=$UUID /var/www/html xfs defaults,nofail 0 2" | sudo tee -a /etc/fstab
sudo mount -a                           # no output means the fstab entry is valid
df -h /var/www/html
```

The UUID is used instead of the device name because device names can change between boots. `nofail` stops a missing disk from blocking boot.

### 6. Install Apache and pull the site from S3

```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo aws s3 sync s3://s3-bucket-staticsite/site /var/www/html
curl http://localhost
```

The sync authenticates through the instance's IAM role. No access keys exist on the server.

### 7. Add backups

`/usr/local/bin/backup.sh`:

```bash
#!/bin/bash
aws s3 sync /var/www/html s3://s3-bucket-staticsite/backups/$(date +%F)/
```

```bash
sudo chmod +x /usr/local/bin/backup.sh
sudo dnf install -y cronie && sudo systemctl enable --now crond
echo "0 2 * * * root /usr/local/bin/backup.sh" | sudo tee /etc/cron.d/site-backup
```

Then a manual EBS snapshot of the 2 GiB data volume from the console as the second backup layer.

## Verification

| Test | What I did | Result |
|---|---|---|
| Update path | Edited the page in CloudShell, synced to S3, pulled on the server | Browser showed the new version |
| Reboot | Rebooted the instance | Site came back; 2 GiB disk still mounted; Apache active |
| Restore | Ran the backup, deleted `index.html`, synced it back from the dated backup folder | Site restored |

## Troubleshooting log

| Symptom | Cause / what I did |
|---|---|
| `The user-provided path ./site does not exist` | Local folder was named `static-site`; fixed the source path |
| `NoSuchBucket` | The bucket name I typed did not match the real name; `aws s3 ls` showed the correct one |
| Session Manager: "instance is not connected" | Confirmed both policies on the role, the role attached to the instance, route table `0.0.0.0/0` to the internet gateway, and the network ACL allow rules. Fell back to EC2 Instance Connect to keep going |
| `dnf` timeout (curl error 28) | Instance had no outbound internet at that moment. Tested with `curl https://checkip.amazonaws.com`; once it returned the public IP, the install succeeded. I did not isolate a single root cause before it cleared |
| Commands run in the wrong terminal | CloudShell (`~ $`) is for editing and uploading to S3; the server (`ec2-user@ip-...`) is for pulling from S3, mounting and Apache |

## Security notes

- The bucket is private. Access is by IAM role only.
- The policy is scoped to one bucket and three actions.
- I opened SSH to `0.0.0.0/0` temporarily so EC2 Instance Connect could work. That is acceptable for a short lab and was removed with the security group at teardown. In real use, rely on Session Manager or restrict the source.
- The site is served over plain HTTP. Production would add CloudFront or a load balancer with HTTPS.

## Cleanup

Order matters because some resources block deletion of others:

1. Terminate the EC2 instance
2. Check **Volumes** and delete any leftover data disk
3. Delete the EBS snapshot
4. Empty, then delete, the S3 bucket
5. Delete the security group
6. Delete the IAM role, then the policy

## Screenshots

| Step | Screenshot |
|---|---|
| Create bucket | ![Create bucket](images/aw1.png) |
| Bucket created | ![Bucket created](images/sw2.png) |
| Policy created | ![Policy created](images/aw3.png) |
| Role created | ![Role created](images/aw4.png) |
| Role with policy | ![Role permissions](images/aw5.png) |
| Trust relationship | ![Trust relationship](images/aw6.png) |
| Security group created | ![Security group](images/aw8.png) |
| SSM policy attached | ![SSM policy](images/aw9.png) |
| Instance launched | ![Instance launched](images/aw10.png) |
| Identify the new disk | ![lsblk](images/aw11.png) |
| Install Apache | ![Install httpd](images/aw12.png) |
| Apache running | ![httpd status](images/aw13.png) |
| File on disk, served locally | ![curl localhost](images/aw14.png) |
| Site in the browser | ![Browser](images/aw15.png) |
| Backup script and first run | ![Backup script](images/aw16.png) |
| Install cron | ![cronie](images/aw17.png) |
| Cron running and scheduled | ![cron schedule](images/aw18.png) |
| Snapshot created | ![Snapshot created](images/aw19.png) |
| Snapshot completed | ![Snapshot completed](images/aw20.png) |
| Update path: Version 2 live | ![Version 2](images/aw21.png) |
| Reboot initiated | ![Reboot](images/aw22.png) |
| After reboot: disk mounted, Apache active, backup run, file deleted | ![After reboot](images/aw23.png) |
| Site broken after deletion (Apache default page) | ![Default page](images/aw24.png) |
| Restore from the S3 backup | ![Restore](images/aw25.png) |
| Site restored | ![Site restored](images/aw26.png) |

## Next steps

- Elastic IP so the address survives stop and start
- User data script to automate the mount and Apache install at launch
- Terraform to build everything as code
- GitHub Actions pipeline: push to the repo, sync to S3, trigger the pull on EC2 with SSM Run Command
- CloudFront + Route 53 + HTTPS in front
- Compare with plain S3 static hosting: same site, no server, and a write-up of when each is the better choice
