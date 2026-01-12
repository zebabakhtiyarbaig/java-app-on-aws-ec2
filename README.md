## Java Application Deployment on AWS EC2

### Overview
This project demonstrates deploying a Java application on an AWS EC2 instance using Amazon Linux.

### Architecture
- AWS EC2 (Amazon Linux)
- Java (Amazon Corretto 17)
- systemd service
- Port 8080 exposed via Security Group

### Steps Performed
- EC2 instance creation and security configuration
- Java installation
- Application deployment
- systemd service configuration
- Logging and troubleshooting
- Auto-start verification after reboot

### Troubleshooting Scenarios
- Service crash recovery
- Permission issues
- Port accessibility problems

### systemd Integration
The Java application is configured as a systemd service to ensure:
- Automatic startup on server reboot
- Restart on failure
- Centralized logging using journalctl

### Outcome
The application runs reliably as a managed Linux service and restarts automatically after failures or reboot.
