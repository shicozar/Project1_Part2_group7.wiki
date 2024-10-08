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

