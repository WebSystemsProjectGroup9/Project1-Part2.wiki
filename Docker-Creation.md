# Creating a Dockerfile

## Dockerfile for Apache Deployment

1. Build Vite project to dist/
```
FROM node:20 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
```

2. Apache (httpd) Server Stage Copy built static files to Apache document root
```
FROM httpd:2.4
COPY --from=build /app/dist/ /usr/local/apache2/htdocs/
```
3. Expose HTTP port
```
EXPOSE 80
```
4. Start Apache in foreground
```
CMD ["httpd-foreground"]
```

# Deployment with Docker on AWS EC2

## 1. Create
1. Launch an EC2 Instance
2. Go to the AWS Management Console → EC2 → Instances → Launch Instance.
3. Choose a Ubuntu AMI.
4. Choose t2.micro or default as the instance type.

5. Configure:

    Key pair (create a new one if needed and download .pem file).

    Security group: allow HTTP (port 80) and SSH (port 22).

6. Launch the instance and connect with key.

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/69537a31-0c0b-453f-9082-d9dd4c76ae24" />


## 2. Install Apache Web Server

1. Update and install Docker:
```
sudo apt update && sudo apt install -y docker.io
```
2. Enable docker
```
sudo systemctl enable --now docker
```
## 3. Build Image and Container

1. Clone the project from Github to Apache directory and go in
```
git clone https://github.com/WebSystemsProjectGroup9/Project1-Part2.git
cd Project1-Part2
```
2. Build the Docker Image
```
sudo docker build -t project1-apache -f DockerContainer/Dockerfile .
```
3. Run the Docker Container
```
sudo docker run -d -p 80:80 project1-apache
```

4. Access the Website with the ip

<img width="1909" height="auto" alt="image" src="https://github.com/user-attachments/assets/7ba4645a-703c-4154-b509-5e924ce90e8d" />

<img width="1910" height="auto" alt="image" src="https://github.com/user-attachments/assets/ae80109f-df36-411a-838f-b1365b99085c" />

<img width="1914" height="auto" alt="image" src="https://github.com/user-attachments/assets/11e42394-37fe-4e56-a9da-00dcfb6e641f" />

<img width="1914" height="auto" alt="image" src="https://github.com/user-attachments/assets/cb17971a-156f-4f57-8a5c-d737f3647c9a" />

<img width="1909" height="auto" alt="image" src="https://github.com/user-attachments/assets/899f9a46-f518-4173-8657-e12b2d5b4f2d" />

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/e5cd9da7-abcd-44d5-809e-8a6ccb5bbce4" />


<img width="1284" height="auto" alt="image" src="https://github.com/user-attachments/assets/ab9b08cc-8d8a-4c59-9702-eb4609859057" />

<img width="1276" height="auto" alt="image" src="https://github.com/user-attachments/assets/9e5e71f8-932b-42d0-8148-1ff866c6a5ca" />

<img width="1189" height="auto" alt="image" src="https://github.com/user-attachments/assets/f0092fea-b68d-4b0c-a140-716a7b01ceb2" />


# Deploy Locally and pull the image

## Create image and container locally

1. Build Docker image
```
docker build -t project1-apache -f DockerContainer/Dockerfile .
```
2. Create label for the image
```
docker tag project1-apache websystemsg9project/project1-apache:latest
```
3. Push to docker hub

<img width="1272" height="auto" alt="image" src="https://github.com/user-attachments/assets/4c6ef335-9e95-4525-bc4b-13f3acbbdacc" />

## EC2 Pull image and run docker container

1. Update and install Apache:
```
sudo apt update && sudo apt install -y docker.io
```
2. Enable docker
```
sudo systemctl enable --now docker
```

3. Pull the image in docker hub into EC2
```
sudo docker pull websystemsg9project/project1-apache:latest
```
4. Run the Docker Container
```
sudo docker run -d -p 80:80 websystemsg9project/project1-apache:latest
```

5. Access the Website with the ip
Interface is the same as previous 

<img width="880" height="auto" alt="image" src="https://github.com/user-attachments/assets/68fcd846-61f8-439a-a8f4-5a00b1ace8d1" />
