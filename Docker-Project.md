# Attempt 1 - Containerized Web Application With Docker, React, and Laravel
[Source](https://medium.com/@jharvey1012/a-beginners-guide-to-creating-a-containerized-web-application-development-environment-with-docker-e903169004ff)

1. Create Project Directory
> - Project
> > - Client
> > - Server

2. Create dockerfile within Client

3. Add following line to docker file
> docker build -t myclient:latest .

4. Build the image using docker build
> docker build -t myclient:latest .

5. Run docker
> docker run -it myclient:latest /bin/sh

6. With console you are now in, install nodejs
> /#apk update
> /#apk add nodejs
> /#npm install -g npm
> /#node -v

7. Add Following to dockerfile
> FROM alpine:latest
> RUN apk update
> RUN apk add nodejs
> RUN npm install -g npm
> RUN node -v

8. Build image
> docker build -t myclient:latest .

9. Navigate to server directory

10. Use command to download dockerfile
> wget https://raw.githubusercontent.com/csschn/SYS-265/refs/heads/main/dockerfile

11. Use command to download nginx.conf file
> wget https://github.com/csschn/SYS-265/blob/main/nginx.conf

12. Use docker build
> docker build -t myserver:latest .

## ERROR HERE
![image](https://github.com/user-attachments/assets/efd303dc-29a5-4610-b336-ba55c25917ed)
- May be php dependancy that isnt working, mismatch of versions, etc


# Attempt 2
[Source](https://medium.com/codex/building-simple-multi-container-application-with-docker-107705c23166)

1. Make project directory

2. Run mongo docker
> docker run --name mongodb --rm -d -p 27017:27017 mongo

3. Write docker file in directory
![image](https://github.com/user-attachments/assets/5fb9716e-b39d-4e9c-88d9-24ee4bf7e013)

4. Create docker image
> docker build -t backend-app

## ERROR HERE
* Docker Would Not Compose

# Attempt 3 - Node.js backend with MongoDB database

1. Make project directory
![image](https://github.com/user-attachments/assets/e722fc60-d10a-46c8-98a1-c66bb2292b0f)

2. Start Backend
> cdbackend
> npm init -y
> npm install express mongoose

3. Install npm if necessary and redo step 2

4. Put this text in app.js
![image](https://github.com/user-attachments/assets/303bd24d-84d4-47ca-bfd4-57ceca20bdfd)

5. Put this in dockerfile
![image](https://github.com/user-attachments/assets/5b9b9bf8-5393-4ddd-b48f-3550074c9505)

6. Create docker-compose.yml file, adding this
![image](https://github.com/user-attachments/assets/9b60ebbd-abac-4ac1-801d-b77640c18e35)

## ERROR HERE

![image](https://github.com/user-attachments/assets/7734b09c-6462-4e01-b6e7-59b16c6b704d)

Not sure how to resolve this

