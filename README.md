# DSO101 Practical Report

**Module:** DSO101 - Continuous Integration and Continuous Deployment  
**Report Type:** Practical README Report  
**Student Name:** Yosel Rai  
**Student ID:** 02250381  

---

## Table of Contents

1. [Practical 1: Basic Linux](#practical-1-basic-linux)
2. [Practical 2: Basic Docker Commands](#practical-2-basic-docker-commands)
3. [Practical 3: Docker Tasks](#practical-3-docker-tasks)
4. [Practical 4: Jenkins](#practical-4-jenkins)
5. [Practical 5: Data Persistence](#practical-5-data-persistence)
6. [Practical 6: Building Image](#practical-6-building-image)
7. [Practical 7: Dockerfile](#practical-7-dockerfile)
8. [Practical 8: Docker Basic Commands - KodeKloud](#practical-8-docker-basic-commands---kodekloud)
9. [Practical 9: Docker Run - KodeKloud](#practical-9-docker-run---kodekloud)
10. [Practical 10: Docker Environment Variables - KodeKloud](#practical-10-docker-environment-variables---kodekloud)
11. [Practical 11: Docker Images - KodeKloud](#practical-11-docker-images---kodekloud)
12. [Practical 12: GitHub Actions and Render - Self Study](#practical-12-github-actions-and-render---self-study)

---

## Practical 1: Basic Linux

### Objective

This practical aimed to get familiar with core Linux commands covering navigation, directory and file management, viewing file contents, searching, networking, system info, and process control.

### Tasks Performed

#### Task 1: Navigation

I practiced basic navigation commands to move around the Linux file system.

```bash
pwd
ls
ls -a
cd ~
cd ..
```
![Practical 1 Screenshot](screenshot/1.png)

#### Task 2: Directory Management

I set up a directory structure to organise my lab files, created additional folders inside the Linux directory, and removed an unwanted one.

```bash
mkdir -p Student_lab/linux/Networking/programming
cd Student_lab/linux
mkdir Commands Scripts
rm -r Networking/programming
```
![Practical 1 Screenshot](screenshot/2.png)


#### Task 3: File Management

I created text files, copied them, renamed them, and moved them into the right folders.

```bash
touch notes.txt
touch practice.txt
cp notes.txt Commands/
mv practice.txt linux_practice.txt
mv linux_practice.txt Scripts/
```
![Practical 1 Screenshot](screenshot/3.png)

#### Task 4: File Viewing

I added some text to `notes.txt` and then used different commands to read and display its contents.

```bash
echo "linux is an open-source OS it is widely used in servers and cloud computing." > notes.txt
cat notes.txt
```
![Practical 1 Screenshot](screenshot/4.png)

#### Task 5: Searching

I used `grep` to search for a specific word in a file and `find` to locate `.txt` files in the directory.

```bash
grep "linux" notes.txt
find Student_lab -name "*.txt"
```
![Practical 1 Screenshot](screenshot/5.png)

#### Task 6: Network Commands

I used network commands to test website connectivity and download a sample file.

```bash
ping google.com
wget <sample-file-url>
```
![Practical 1 Screenshot](screenshot/6.png)

#### Task 7: System Information

I checked details about the OS version, kernel, current user, and how long the system has been running.

```bash
cat /etc/os-release
uname -r
whoami
uptime
```
![Practical 1 Screenshot](screenshot/7.png)

#### Task 8: Process Management

I listed running processes, monitored them in real time, and stopped one using its process ID.

```bash
ps
Top
kill <process_id>
```
![Practical 1 Screenshot](screenshot/8.png)
![Practical 1 Screenshot](screenshot/9.png)

#### Task 9: Bonus Task

I created a file using `echo` and appended a second line to the same file.

```bash
echo "LINUX PRACTICE Lab" > lab.txt
echo "This is another line" >> lab.txt
cat lab.txt
```
![Practical 1 Screenshot](screenshot/10.png)

### Learning Outcome

Through this practical, I got hands-on experience with essential Linux commands for managing files, directories, processes, and system information. These are skills I will need when working with servers, Docker, Jenkins, and cloud-based deployment environments.


---

## Practical 2: Basic Docker Commands

### Objective

This practical focused on getting comfortable with the fundamental Docker commands — things like starting and stopping containers, removing them, managing images, checking container contents, and running containers in the background.

### Tasks Performed

#### Task 1: Start a Container

I started a CentOS 7 container using the `docker run` command.

```bash
docker run centos:7
```
![Practical 1 Screenshot](screenshot/11.png)

#### Task 2: List Running and All Containers

I used `docker ps` and `docker ps -a` to see which containers were running and which had exited.

```bash
docker ps
docker ps -a
```
![Practical 1 Screenshot](screenshot/14.png)

#### Task 3: Stop a Container

I stopped a running container by referencing its container ID or name.

```bash
docker stop <container_id>
```
![Practical 1 Screenshot](screenshot/15.png)


#### Task 4: Remove a Container

I removed a stopped container using `docker rm`.

```bash
docker rm <container_id>
```
![Practical 1 Screenshot](screenshot/16.png)

#### Task 5: Show Docker Images

I listed the Docker images available on my local machine.

```bash
docker images
```
![Practical 1 Screenshot](screenshot/17.png)

#### Task 6: Remove Docker Image

After stopping and deleting the container, I removed the Docker image it was using.

```bash
docker rmi <image_name>
```


#### Task 7: Pull Docker Images

I downloaded an image from Docker Hub using `docker pull`.

```bash
docker pull <image_name>
```
![Practical 1 Screenshot](screenshot/18.png)

#### Task 8: Inspect Container File Contents

I viewed the `/etc/hosts` file inside a running container without needing to open an interactive shell.

```bash
docker exec <container_id> cat /etc/hosts
```
![Practical 1 Screenshot](screenshot/19.png)

#### Task 9: Show Docker Version

I checked which version of Docker was installed on the system.

```bash
docker --version
```
![Practical 1 Screenshot](screenshot/20.png)

#### Task 10: Rename a Container

I renamed a container using the `docker rename` command.

```bash
docker rename <old_name> <new_name>
```
![Practical 1 Screenshot](screenshot/21.png)

#### Task 11: Run a Container in Detached Mode

I started a container in detached mode so it would keep running in the background.

```bash
docker run -d centos:7
```
![Practical 1 Screenshot](screenshot/22.png)

#### Task 12: Run a Container for a Specific Time

I ran a container for 20 seconds by passing a `sleep` command to it.

```bash
docker run -d centos:7 sleep 20
```

### Learning Outcome

This practical helped me understand how Docker containers and images work together. I learned that images need to be available before containers can be created from them, and that containers should be properly stopped and removed before deleting the image they depend on.

---

## Practical 3: Docker Tasks

### Objective

This practical involved trying out specific Docker container behaviours, including running containers with a custom exit code and creating a simple timer inside a container.

### Tasks Performed

#### Task 1: Stop a Docker Container with Exit Code 130

I ran a CentOS 7 container with a command that deliberately exits using code `130`.

```bash
docker run centos:7 /bin/bash -c "exit 130"
```

The exit code was verified using:

```bash
docker ps -a
```

#### Task 2: Create a Timer in Docker

I used an Alpine container to print the current date and time once every second in a loop.

```bash
docker run alpine sh -c "while true; do date; sleep 1; done"
```

### Learning Outcome

This practical showed me that containers can run custom commands on startup. I also learned how exit codes can help identify why a container stopped, and how simple shell scripts can be run directly inside containers.


---

## Practical 4: Jenkins

### Objective

This practical covered pulling and running Jenkins in Docker, inspecting the container's details, mapping it to port `8080`, and completing the initial setup through the browser.

### Tasks Performed

#### Task 1: Pull Jenkins Image

I pulled the latest Jenkins image from Docker Hub.

```bash
docker pull jenkins/jenkins:latest
```

#### Task 2: Check If Jenkins Container Is Running

I checked whether the Jenkins container was running using:

```bash
docker ps
```

#### Task 3: Inspect Container Details

I inspected the Jenkins container to find its port, IP address, and gateway.

```bash
docker inspect <container_id>
```

Details I noted:

- Port: `8080`
- IP Address: `172.17.0.2:8080`
- Gateway: `172.17.0.1`

#### Task 4: Perform Port Mapping

I started Jenkins with port mapping so it could be accessed from my local machine.

```bash
docker run -p 8080:8080 jenkins/jenkins:latest
```

I copied the initial Jenkins password from the terminal output.

#### Task 5: Open Jenkins in Browser

I opened Jenkins in the browser at:

```text
http://localhost:8080
```

I used the password from the terminal to unlock Jenkins and completed the setup.

### Learning Outcome

I learned how to run Jenkins inside a Docker container and access it via the browser using port mapping. The initial admin password step during setup was something I hadn't seen before, and it made sense once I understood how Jenkins handles first-time configuration.



---

## Practical 5: Data Persistence

### Objective

This practical was about understanding how Docker handles data persistence — specifically, how to use volumes to keep Jenkins data safe even if the container is removed.

### Tasks Performed

#### Task 1: Create a Local Directory

I created a local directory to store Jenkins data outside the container.

```bash
mkdir my-jenkins-data
```

#### Task 2: Perform Port Mapping and Volume Mapping

I launched Jenkins with both port mapping and volume mapping so data would persist on my machine.

```bash
docker run -p 8080:8080 -v my-jenkins-data:/var/jenkins_home jenkins/jenkins:latest
```

This volume stores Jenkins configuration, plugins, jobs, and other data outside the container so it isn't lost when the container stops.

#### Task 3: Install Python Libraries and Packages

As part of the lab activity, I installed Python libraries inside the Jenkins environment to prepare it for automation tasks that might require Python.

```bash
pip install <package_name>
```

### Learning Outcome

I learned that Docker containers are stateless by default, which means data gets wiped when a container is removed. Using volumes is how you get around this they let you persist important application data across container restarts and recreations.


---

## Practical 6: Building Image

### Objective

The goal of this practical was to build a Docker image for a simple web server application, run it as a container, and push the image to Docker Hub.

### Tasks Performed

#### Task 1: Start Web Server

I created a local project folder for the application.

```bash
mkdir -p ~/myapp
cd ~/myapp
```

I wrote a Python application file (`app.py`) and tested it locally.

```bash
python3 app.py
```

Then I created a Dockerfile inside the project folder.

```bash
nano Dockerfile
```

I built the Docker image and ran it as a container.

```bash
docker build -t flaskapp .
docker run -p 8080:8080 flaskapp
```

#### Task 2: Push Image to Docker Hub

I tagged the image with my Docker Hub username.

```bash
docker build . -t RUMX69/<image_name>
```

Then I pushed it to Docker Hub.

```bash
docker push RUMX69/<image_name>
```

### Learning Outcome

I learned how to package an application into a Docker image and run it as a container. I also understood how to tag images properly and push them to Docker Hub so they can be used on other machines or environments.



---

## Practical 7: Dockerfile

### Objective

This practical focused on writing a basic Dockerfile for a Python Flask application and understanding what each instruction does.

### Dockerfile Used

```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY . .

RUN pip install flask

EXPOSE 8080

CMD ["python", "app.py"]
```

### Explanation

- `FROM python:3.10-slim` uses a lightweight Python base image.
- `WORKDIR /app` sets the working directory inside the container.
- `COPY . .` copies all project files into the container.
- `RUN pip install flask` installs the Flask dependency inside the image.
- `EXPOSE 8080` indicates that the app listens on port `8080`.
- `CMD ["python", "app.py"]` is the command that runs when the container starts.

### Learning Outcome

I learned how Dockerfiles work as a blueprint for building Docker images. Each instruction adds a layer to the image, and following this structure makes application setup consistent and reproducible across any environment.


---

## Practical 8: Docker Basic Commands - KodeKloud

### Objective

This practical involved completing the KodeKloud Docker basic commands lab to solidify my understanding of everyday Docker CLI commands.

### Tasks Performed

I went through the KodeKloud lab and practised managing Docker containers and images from scratch. The tasks included checking the Docker version, listing containers and images, running new containers, stopping them, and cleaning up.

Commands I practised:

```bash
docker --version
docker ps
docker ps -a
docker images
docker run <image_name>
docker stop <container_id>
docker rm <container_id>
```

### Learning Outcome

The KodeKloud lab gave me a chance to practise Docker commands in a guided environment. I feel more confident now managing the full container lifecycle from pulling images to removing stopped containers.



---

## Practical 9: Docker Run - KodeKloud

### Objective

This practical was about exploring the different options available with the `docker run` command through the KodeKloud Docker Run lab.

### Tasks Performed

I used `docker run` with various flags to understand how containers can be started, named, backgrounded, and given port mappings or custom commands.

Commands I practised:

```bash
docker run nginx
docker run -d nginx
docker run --name my-nginx nginx
docker run -p 8080:80 nginx
docker run ubuntu sleep 10
```

### Learning Outcome

I now understand why `docker run` is such a central command in Docker it handles everything from pulling the image to creating and starting the container. Flags like `-d`, `--name`, and `-p` are things I'll use regularly in real deployments.

### Screenshot Placeholder

![Practical 9 Screenshot](screenshot/23.png)

---

## Practical 10: Docker Environment Variables - KodeKloud

### Objective

This practical taught me how to pass environment variables into Docker containers, using the KodeKloud Docker Environment Variables lab.

### Tasks Performed

I passed configuration values into containers using the `-e` flag. This is how you provide things like database credentials, app settings, or colour themes without modifying the application code itself.

Commands I practised:

```bash
docker run -e APP_COLOR=blue simple-webapp-color
docker run -e MYSQL_ROOT_PASSWORD=password mysql
docker inspect <container_id>
```

### Learning Outcome

I learned that environment variables make containers much more flexible. Instead of hardcoding settings, you can configure the same image differently for development, testing, and production just by changing the variables passed in at runtime.


---

## Practical 11: Docker Images - KodeKloud

### Objective

This practical deepened my understanding of Docker images — how they're structured in layers, how Dockerfiles build them, and how they can be tagged and pushed to a registry.

### Tasks Performed

I worked through the KodeKloud lab, practising image management from listing and pulling to building, tagging, and pushing to Docker Hub.

Commands I practised:

```bash
docker images
docker pull <image_name>
docker rmi <image_name>
docker build -t <image_name> .
docker tag <image_name> <username>/<image_name>
docker push <username>/<image_name>
```

### Learning Outcome

I came away from this lab understanding that images are the foundation of everything in Docker containers are just running instances of them. I also got more practice with Dockerfiles and pushing images to Docker Hub for sharing or deployment.


---

## Practical 12: GitHub Actions, Render, and Vercel - Self Study

### Objective

This self-study practical was about setting up a CI/CD pipeline using GitHub Actions and exploring two different deployment platforms — Render and Vercel — to understand how automatic deployments work in practice.

### Tasks Performed

#### Step 1: Create or Use a GitHub Repository

I created a project repository on GitHub and pushed my project files to it.

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <repository_url>
git push -u origin main
```

#### Step 2: Create GitHub Actions Workflow

I created a workflow file inside the `.github/workflows/` directory.

File path:

```text
.github/workflows/deploy.yml
```

Example workflow:

```yaml
name: Deploy to Render

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Run Build Step
        run: echo "Build step completed successfully"
```

#### Step 3: Connect Project to Render

I connected the GitHub repository to Render and configured the deployment settings based on the project type.

Render settings I used for a static site:

```text
Service Type: Static Site
Branch: main
Build Command: empty or required build command
Publish Directory: .
```

#### Step 4: Deploy Project to Vercel

As an additional deployment option, I also deployed the same project to Vercel. I signed in to Vercel using my GitHub account, then imported the repository directly from GitHub.

Vercel automatically detected the project type and configured the build settings. I reviewed the settings and clicked **Deploy**.

```text
Framework Preset: Auto-detected (or selected manually)
Branch: main
Build Command: (auto-filled or left as default)
Output Directory: (auto-filled or left as default)
```

Once the deployment finished, Vercel provided a live URL for the project.

#### Step 5: Connect Vercel to GitHub for Automatic Deployment

After the initial deployment, I linked Vercel to my GitHub repository so that any future push to the `main` branch would trigger an automatic redeploy.

Vercel handled this automatically after the repository was imported no extra workflow file was needed. I tested it by pushing a small change:

```bash
git add .
git commit -m "Test Vercel auto-deploy"
git push
```

Vercel picked up the push and redeployed the application within seconds.

#### Step 6: Test Automatic Deployment on Render

I also verified that Render's auto-deploy was still working alongside Vercel by pushing another update and checking both platforms.

```bash
git add .
git commit -m "Test automatic deployment"
git push
```

### Learning Outcome

This practical helped me compare two popular deployment platforms side by side. Render is great for backend services and Docker-based deployments, while Vercel is extremely quick to set up for frontend projects and handles CI/CD out of the box without needing a separate GitHub Actions workflow. Using both taught me that the right platform depends on the type of project and that understanding multiple options makes you more flexible as a developer.

---

## Overall Conclusion

Working through these DSO101 practicals gave me a solid foundation in Linux, Docker, Jenkins, data persistence, Dockerfiles, Docker Hub, GitHub Actions, Render, and Vercel. I now understand how these tools connect in a real DevOps workflow from writing code and packaging it in containers, to automating builds and deploying to the cloud. Trying out both Render and Vercel in the self-study also showed me that there are multiple valid ways to set up a CI/CD pipeline, and choosing the right tool depends on the nature of the project. The hands-on nature of all these practicals made it much easier to see how everything fits together, and I feel more confident applying these skills going forward.

---
