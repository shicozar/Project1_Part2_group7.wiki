``
### **Docker Creation and Deployment**
```markdown
# Docker Creation and Deployment

## Docker Setup
1. Created a **Dockerfile** to containerize the website and the required software.
### Dockerfile:

```Dockerfile
FROM nginx:alpine
WORKDIR /usr/share/nginx/html
COPY . .
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
``````

2. Build the Docker image:

`docker build -t aryanbh10/project1group7 .`

3. Push the image on Dockerhub:

`docker push -t aryanbh10/project1group7`

[Screenshot of Docker container on Docker hub]

<img width="1440" alt="Screenshot 2024-10-07 at 10 03 14 PM" src="https://github.com/user-attachments/assets/93219e66-b468-420f-ad36-80231df4fccf">


