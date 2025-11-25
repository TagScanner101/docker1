1) Project files (create locally)
Create a folder called travel-agency and add these files.
File tree
travel-agency/
├── index.html
├── about.html
├── styles.css
├── Dockerfile
└── .dockerignore

index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Travel Agency</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header>
    <h1>Explore the World with Us</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="about.html">About Us</a>
    </nav>
  </header>

  <section class="hero">
    <h2>Your Journey Begins Here</h2>
    <p>Best travel packages, affordable rates & unforgettable experiences.</p>
  </section>

  <section class="cards">
    <div class="card">
      <h3>Beach Getaway</h3>
      <p>Relax on pristine sandy beaches.</p>
    </div>
    <div class="card">
      <h3>Mountain Escape</h3>
      <p>Hike and explore scenic mountain trails.</p>
    </div>
  </section>

  <footer>
    <p>© 2025 Travel Agency | All Rights Reserved</p>
  </footer>
</body>
</html>

about.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>About Us - Travel Agency</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header>
    <h1>About Us</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="about.html">About Us</a>
    </nav>
  </header>

  <section class="content">
    <h2>Who We Are</h2>
    <p>We are a trusted travel agency providing memorable holiday experiences worldwide.</p>
    <p>Contact us at: info@travelagency.example</p>
  </section>

  <footer>
    <p>© 2025 Travel Agency | All Rights Reserved</p>
  </footer>
</body>
</html>

styles.css
* { box-sizing: border-box; }
body {
  font-family: Arial, Helvetica, sans-serif;
  margin: 0;
  background: #f5f7fb;
  color: #222;
}
header {
  background: #0077cc;
  color: #fff;
  padding: 18px 12px;
  text-align: center;
}
nav a {
  color: #fff;
  margin: 0 10px;
  text-decoration: none;
  font-weight: 600;
}
.hero {
  background: linear-gradient(90deg,#e8f4ff,#ffffff);
  padding: 40px 16px;
  text-align: center;
}
.cards {
  display: flex;
  gap: 16px;
  padding: 20px;
  justify-content: center;
}
.card {
  background: #fff;
  padding: 20px;
  width: 260px;
  border-radius: 10px;
  box-shadow: 0 6px 18px rgba(0,0,0,0.08);
}
.content { padding: 24px; }
footer {
  background:#222;
  color:#fff;
  text-align:center;
  padding:10px;
  position: fixed;
  bottom: 0;
  width: 100%;
}

Dockerfile
# Use a small web server image that serves static files
FROM nginx:alpine

# Remove the default nginx static files
RUN rm -rf /usr/share/nginx/html/*

# Copy current directory contents to nginx html folder
COPY . /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]

.dockerignore
.git
.gitignore
node_modules
*.log
Dockerfile*


2) Initialize Git & push to GitHub (so other PC can clone)
If you already have a GitHub repo, skip creation steps and only push. Otherwise:
Open terminal in the travel-agency folder and run:
git init
git add .
git commit -m "Initial travel agency website"

Create a GitHub repository:


Go to github.com → New repository → name travel-agency (public or private).


Copy the repo URL (HTTPS or SSH).


Push local repo to GitHub (replace <your-git-url> with your repo URL):
git remote add origin <your-git-url>
git branch -M main
git push -u origin main

Verify on GitHub that your files are visible.

3) Install Docker on the target PC (where you want to run it)
Install Docker Desktop (Windows/macOS) or Docker Engine (Linux).


Windows/macOS: download Docker Desktop from docker.com and install. Follow its instructions and ensure Docker is running.


Linux (Ubuntu example):


sudo apt update
sudo apt install -y apt-transport-https ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
sudo usermod -aG docker $USER      # log out/in or `newgrp docker` to apply

After install, verify:
docker --version
docker run hello-world


4) Clone the repo on the other PC
On the other PC open terminal and run:
git clone https://github.com/<your-username>/travel-agency.git
cd travel-agency

(Or use your SSH URL if using SSH keys.)

5) Two ways to build Docker image on the other PC
Option A — Build from the local cloned repo
From inside travel-agency folder:
docker build -t travel-agency:latest .

This creates a Docker image called travel-agency.
Option B — Build directly from GitHub (no clone required)
docker build -t travel-agency:latest https://github.com/<your-username>/travel-agency.git


6) Run the Docker container (map port so website is accessible)
Run with port mapping 8080 → 80 (host:container):
docker run -d --name travel-site -p 8080:80 travel-agency:latest



-d runs detached (background).


--name travel-site gives the container a friendly name.


-p 8080:80 maps host port 8080 to container port 80.


Open a browser on that PC and go to:
http://localhost:8080

You should see the Home page. Click About to view about.html.

7) Useful Docker commands (verify and manage)
List running containers:
docker ps

See container logs:
docker logs travel-site

Stop container:
docker stop travel-site

Remove container:
docker rm travel-site

Remove image:
docker rmi travel-agency:latest

If you changed files and want a new image, rebuild and restart:
docker build -t travel-agency:latest .
docker stop travel-site && docker rm travel-site
docker run -d --name travel-site -p 8080:80 travel-agency:latest


8) Common problems & fixes
Problem: docker: command not found or Docker desktop not running


Ensure Docker Desktop is started (Windows/macOS) or Docker daemon is running (Linux).


On Windows, enable WSL2 backend if required.


Problem: page doesn't load in browser


Check docker ps to confirm container is running.


Ensure correct port mapped (use -p 8080:80 and open http://localhost:8080).


If using a VM, use VM IP instead of localhost.


Firewall: ensure host firewall allows incoming connections on the chosen port (8080).


Problem: Permission denied building files


On Linux, preface docker command with sudo, or add user to docker group (sudo usermod -aG docker $USER and re-login).


Problem: old version of site still shows


Browser cache: hard refresh (Ctrl+F5) or open in incognito.


Confirm container uses latest image; remove old containers/images and rebuild.



9) Optional: Push Docker image to Docker Hub (so other PC can docker pull)
If you prefer to pull the image instead of building:


Create Docker Hub account.


Tag image:


docker tag travel-agency:latest <dockerhub-username>/travel-agency:latest



Login:


docker login



Push:


docker push <dockerhub-username>/travel-agency:latest

On other PC:
docker pull <dockerhub-username>/travel-agency:latest
docker run -d -p 8080:80 <dockerhub-username>/travel-agency:latest


10) Quick checklist to hand to someone else (short version)


Install Docker.


Clone repo: git clone https://github.com/you/travel-agency.git


cd travel-agency


Build: docker build -t travel-agency . OR docker build -t travel-agency https://github.com/you/travel-agency.git


Run: docker run -d --name travel-site -p 8080:80 travel-agency


Open http://localhost:8080



If you want, I can:


Make a single README.md you can push to GitHub with all commands above (I can generate it now).


Produce a Docker Compose file (so docker-compose up works).


Make the site prettier or add images and show how to serve them.


Which of those would help you most?
