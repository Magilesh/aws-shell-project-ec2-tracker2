# EC2 Monitoring Shell Script

This project uses AWS CLI and shell scripting to fetch EC2 instance
details from an AWS EC2 instance using IAM Role authentication.

## Features
- Fetch EC2 instance details
- Uses AWS CLI v2
- IAM Role based authentication (no hardcoded credentials)
- AWS CLI pager disabled for smooth execution

## Prerequisites
- EC2 instance with IAM role attached
- AWS CLI v2 installed
- Linux (Ubuntu)

## Usage
```bash
chmod +x monitor_ec2.sh
./monitor_ec2.sh
