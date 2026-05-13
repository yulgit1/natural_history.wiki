sudo vi /etc/systemd/system/puma.service\
sudo systemctl edit puma.service (test only, doesn't commit)\
sudo systemctl edit --full puma.service


sudo cp /opt/natural_history/scripts/puma.service /etc/systemd/system/puma.service\
sudo systemctl daemon-reload\
sudo systemctl enable puma\
sudo systemctl start puma\

for solr using crontab -e\
@reboot /opt/solr_boot.sh

[Unit]
   2 Description=Puma HTTP Server (natural_history)                                                                                                                                                                                                 
   3 After=network.target
   4
   5 [Service]
   6 Type=forking
   7 User=ec2-user
   8 Group=ec2-user
   9 WorkingDirectory=/opt/natural_history
  10
  11 Environment=RAILS_ENV=production
  12 Environment=HOME=/home/ec2-user
  13
  14 PIDFile=/home/ec2-user/puma/puma.pid
  15
  16 ExecStart=/opt/natural_history/scripts/puma_start.sh
  17 ExecStop=/bin/kill -SIGTERM $MAINPID
  18 ExecReload=/bin/kill -SIGUSR2 $MAINPID
  19
  20 TimeoutStartSec=60
  21 TimeoutStopSec=30
  22 Restart=on-failure
  23 RestartSec=5
  24
  25 StandardOutput=append:/home/ec2-user/puma/stdout
  26 StandardError=append:/home/ec2-user/puma/stderr
  27
  28 [Install]
  29 WantedBy=multi-user.target
