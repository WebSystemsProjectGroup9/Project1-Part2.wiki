# Creating a Dockerfile

## Dockerfile for Apache Deployment

### 1. Build Vite project to dist/
```
FROM node:20 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
```

### 2. Build Vite project to dist/
```
RUN npm run build
```

### 3. Apache (httpd) Server Stage Copy built static files to Apache document root
```
FROM httpd:2.4
COPY --from=build /app/dist/ /usr/local/apache2/htdocs/
```
### 4. Expose HTTP port
```
EXPOSE 80
```
### 5. Start Apache in foreground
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

### 1. Update and install Apache:
```
sudo apt update && sudo apt install -y docker.io
```
### 2. Enable docker
```
sudo systemctl enable --now docker
```
### 3. Clone the project from Github to Apache directory and go in
```
git clone https://github.com/WebSystemsProjectGroup9/Project1-Part2.git
cd Project1-Part2
```
### 4. Build the Docker Image
```
sudo docker build -t project1-apache -f DockerContainer/Dockerfile .
```
### 5. Run the Docker Container
```
sudo docker run -d -p 80:80 project1-apache
```

### 6. Access the Website with the ip

<img width="1874" height="auto" alt="image" src="https://github.com/user-attachments/assets/76fd626b-9b00-44c1-b230-f4251b2a99cc" />

<img width="1902" height="auto" alt="image" src="https://github.com/user-attachments/assets/76c0863b-e1f5-4c6c-967f-061f444116f3" />

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/03670e61-15b1-4137-8b77-f68147881f22" />

<img width="1916" height="auto" alt="image" src="https://github.com/user-attachments/assets/dbf5226a-ea4d-448c-8567-a7399de4bd04" />

<img width="1915" height="auto" alt="image" src="https://github.com/user-attachments/assets/369471ef-bd1b-4518-b8a2-b381ece49df0" />

<img width="1039" height="auto" alt="image" src="https://github.com/user-attachments/assets/64398557-9a9f-4759-b4ee-b789fbb27e0e" />

<img width="434" height="auto" alt="image" src="https://github.com/user-attachments/assets/6f891b4f-80de-48dd-a53b-4d49463a6f83" />

<img width="1349" height="auto" alt="image" src="https://github.com/user-attachments/assets/40c23f2e-c535-4701-9690-55082c8296f7" />

<img width="1920" height="auto" alt="image" src="https://github.com/user-attachments/assets/5d6a03ff-a17a-4102-b8c0-c27abc0f1b3f" />

<img width="1918" height="auto" alt="image" src="https://github.com/user-attachments/assets/55dd010a-c777-4fb6-9a04-62eaa407ac07" />
