# AWS EC2 Deployment

## 1. Launch an EC2 Instance

1. Go to the **AWS Console** and launch an EC2 instance.
2. Choose an **Amazon Linux** AMI or **Ubuntu**.
3. Select an instance type (e.g., `t4g.micro`).
4. Configure security group rules to allow inbound HTTP traffic on port 80.

## 2. Connect to EC2 instance using SSH Command
```bash
ssh -i <pem file location> ec2-user@<public ip of ec2>  
```
## 3. Install Docker on EC2
```bash

sudo yum update -y
sudo yum install docker -y
sudo service docker start
```

## 3. Pull your docker image and run the container
```bash

docker pull your-dockerhub-username/your-image-name
docker run -d -p 80:3000 your-dockerhub-username/your-image-name
```
## Screenshots

1. Building a docker image
<img width="1025" alt="Screenshot 2024-10-07 at 11 04 54 PM" src="https://github.com/user-attachments/assets/29832ad0-d7a1-4c1d-844e-1d6ef9a1cd39">

2. Pulling a docker image and running on EC2
<img width="1440" alt="Screenshot 2024-10-07 at 1 54 33 PM" src="https://github.com/user-attachments/assets/07fcf2db-940c-4930-869f-4fe8b8be8c1e">


