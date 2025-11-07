# Borg-Backup-Scheduling- CentOS-7.0
sudo yum update
sudo yum upgrade
sudo dnf update -y
   sudo yum install samba
   sudo yum install samba samba-client samba-common –y
  sudo dnf install epel-release –y
  sudo dnf install borgbackup –y
  borg –version
  sudo dnf install python3-pip gcc python3-devel –y
  pip3 install --user borgbackup
  sudo dnf install borgbackup -y
  sudo dnf install epel-release -y
  sudo dnf update -y
  sudo dnf install borgbackup -y
  dnf search borgbackup
  dnf info borgbackup
  sudo dnf install python3-pip -y
  sudo dnf groupinstall "Development Tools" -y
  sudo dnf install python3-devel gcc -y


#Must and should Steps
borg init --encryption=repokey #mention the where to store the folder


#need to run this command
sudo sh -c 'echo "key-passphare" > /root/.borg-passphrase'

#need to give permission 
sudo chmod 600 /root/.borg-passphrase


vi /hourly_borg_backup.sh
#Hourly
#!/bin/bash
# Mount backup server if not already mounted
if ! mountpoint -q /mounted point; then
  echo ">>> Mounting backup server..."
  mount -t nfs 192.168.x.x:storage nfs path /mounted point  || {
    echo "Mount failed, exiting."
    exit 1
  }
fi
# Borg passphrase
export BORG_PASSCOMMAND="cat /root/.borg-passphrase"
# Repositories
REPOS=(
#Foldername 
  "/mounted point/Hourly/Foldername/filename"
)
# Sources
SOURCES=(
#Foldername
    "/source path/Foldername/filename"
)
DATE=$(date +%Y-%m-%d_%H-%M)
# Run backups
for i in "${!REPOS[@]}"; do
REPO="${REPOS[$i]}"
  SOURCE="${SOURCES[$i]}"
  echo "=== Backing up $SOURCE to $REPO ==="
  borg create --stats --compression lz4 \
    "$REPO::Hourly-${DATE}" \
    "$SOURCE"
  borg prune -v "$REPO" \
    --glob-archives "Hourly-*" \
    --keep-hourly=24 \
    --keep-daily=7 \
    --keep-weekly=4 \
    --keep-monthly=6
  echo "=== Finished $REPO ==="
done
# Must give the permissions
sudo chmod +x /usr/local/bin/borg_hourly_backup.sh

