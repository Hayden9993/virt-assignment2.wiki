# Installing Prometheus

Once I had created the web server and was able to access it the first step is installing prometheus
  
[I found this quick start guide to help with my creation process](https://www.cherryservers.com/blog/install-prometheus-ubuntu)
  
In order to install prometheus I first updated the apt repository to keep my packages up to date
  
![image](https://github.com/user-attachments/assets/cf94dc9c-fdbc-47a4-b8e1-3648bb5d6b01)
  
Next was adding the prometheus user and group
  
![image](https://github.com/user-attachments/assets/82f0fa24-3cdf-4bd8-a40f-be4e3c928736)
  
Next was to create the file structure for prometheus and wget the install zip
  
![image](https://github.com/user-attachments/assets/b81581ae-f46a-4847-9a65-3da3171ad00a)
  
Then extract the zip contents
  
![image](https://github.com/user-attachments/assets/76f62b79-9e51-4839-b414-ca16457cafcf)
  
The final step of the install was to move all the files to their relevant places and to ensure correct permissions
  
![image](https://github.com/user-attachments/assets/744009ff-1098-4f38-a4b0-22b20abf4205)
  
# Creating Prometheus service

Modifying file ```/etc/systemd/system/prometheus.service```
```
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```

Once the prometheus systemd file is created I reloaded the daemon and then enabled and started the prometheus service
  
![image](https://github.com/user-attachments/assets/0e3851cd-22b1-47bd-8f77-dfc2e4e6cba7)
  
As we can see above the prometheus service is running the last thing to try to confirm that the inital setup is complete is to try and connect to it through the web.
  
![image](https://github.com/user-attachments/assets/d245c331-b6ed-4891-8ac8-e29f8cac2e8d)
  
This was successful now I just need to add things to monitor and alerts
  
# Adding an alert to prometheus

In order to showcase usage of prometheus I have decided to create an alert for when a service goes down
  
To start I need to add a line in the prometheus.yml file at ```/etc/prometheus``` to include a rule file
  
![image](https://github.com/user-attachments/assets/42d4f0eb-6116-4cd1-a8fc-18a81dc5ffd6)
  
I then created this rule file in the same directory

```
groups:
  - name: service_alerts
    rules:
      - alert: ServiceDown
        expr: up == 0
        for: 2m  # Alert if the service is down for more than 2 minutes
        labels:
          severity: critical
        annotations:
          summary: "Service {{ $labels.job }} is down"
          description: "The service {{ $labels.job }} at {{ $labels.instance }} is not reachable for more than 2 minutes."
```
  
After adding this alert I simply need to restart the prometheus service 
  
![image](https://github.com/user-attachments/assets/546933da-2c2c-49ff-90b7-cebc49594c6e)

Now we can see that when our prometheus service is down with the up alert (although when prometheus is down we wont be able to use prometheus to see that it is down).
  
![image](https://github.com/user-attachments/assets/e9373603-a220-4498-b6b9-23631ad0fdd6)
  
This is because prometheus is the only scrape job currently.
  




  
