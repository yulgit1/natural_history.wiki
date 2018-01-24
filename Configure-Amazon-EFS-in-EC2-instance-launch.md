#cloud-config
package_upgrade: true
packages:
- nfs-utils
runcmd:
- mkdir -p /var/www/html/bertram-images/
- chown ec2-user:ec2-user /var/www/html/bertram-images/
- echo "fs-f72b36be.efs.us-east-1.amazonaws.com:/ /var/www/html/bertram-images nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 0 0" >> /etc/fstab