This lab moves from local Git branching into **DevOps and CI/CD**. We will build a simple Python web application, containerize it using **Docker**, and automate the build process using **GitLab CI/CD**.

### Prerequisites
*   A **GitLab** account.
*   A **Docker Hub** account.
*   **Docker** installed on your local machine.
*   **Git** installed.

---

## Lab: Building a CI/CD Pipeline for a Containerized App

### Step 1: Create a local Git repo
Open your terminal and set up your project structure.
```bash
mkdir flask-ci-app && cd flask-ci-app
git init
```

### Step 2: Create a GitLab Repository
1. Log in to [GitLab.local](https://gitlab.local).
2. Click **New Project** > **Create empty project**.
3. Name it `flask-ci-app` or anything.
4. Click **Create project**.

### Step 3: Add GitLab remote to the local repo
Copy the URL of your new GitLab project (the HTTPS version).
```bash
git remote add origin <YOUR_GITLAB_PROJECT_URL>
```

### Step 4: Create a Registry and PAT on Docker Hub

You need a place for your image to live and a secure way for GitLab to talk to Docker Hub.

    Create Repository:

        Log in to Docker Hub.

        Click Create Repository.

        Name it `flask-app` or anything. Set it to Public.

    Create Personal Access Token (PAT):

        Click on your Profile Icon (top right) > Account Settings.

        Navigate to Security > Personal Access Tokens.

        Click Generate New Token.

        Description: gitlab-pipeline-token.

        Access Permissions: Read, Write, Delete.

        Copy the token immediately! (You won't see it again).

### Step 5: Configure GitLab CI/CD Variables

Crucial: Never put your Docker Hub password in your code. We store it securely in GitLab.

    In your GitLab Project, go to Settings (bottom left) > CI/CD.

    Expand the Variables section.

    Add two variables:

        Key: DOCKER_HUB_USER | Value: Your-Docker-Hub-Username

        Key: DOCKER_HUB_PWD | Value: Your-Docker-Hub-PAT-Generated-In-Step-3

        (Keep "Protect variable" and "Mask variable" checked for the password).


### Step 6: Create the Application Files
We need three files to make this a "Better Application": the code, the Docker instructions, and the Pipeline instructions.

**File 1: `app.py` (The Application)**
```python
from flask import Flask
import os

app = Flask(__name__)

@app.route('/')
def hello():
    version = os.getenv('VERSION', '1.0.0')
    return f"<h1>Hello from GitLab CI!</h1><p>App Version: {version}</p>"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

**File 2: `Dockerfile` (The Container Instructions)**
```dockerfile
FROM python:3.9-slim
WORKDIR /app
RUN pip install flask
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

**File 3: `.gitlab-ci.yml` (The Pipeline Config)**
This file tells GitLab to build your Docker image and store it in its Container Registry.
```yml
variables:
  DOCKER_TLS_CERTDIR: ""
  DOCKER_HOST: tcp://docker:2375

services:
  - name: docker:24.0.5-dind
    alias: docker

stages:
  - build

build_image:
  stage: build
  script:
    # Use PWD for the password, not USER
    - docker login -u $DOCKER_HUB_USER -p $DOCKER_HUB_PWD
    # Added the "." at the end
    - docker build -t $DOCKER_HUB_USER/flask-app:latest .
    - docker push $DOCKER_HUB_USER/flask-app:latest
```

### Step 7: Commit and Push
```bash
git add .
git commit -m "feat: initial app with docker and ci pipeline"
git branch -M main
# When prompted for password, use the Access Token you just created
git push -u origin main
```

### Step 8: Observe the Pipeline Execution
1. Go to your GitLab Project.
2. On the left sidebar, go to **Build** > **Pipelines**.
3. You will see a "Running" status. Click on it to see the logs.
4. Once the pipeline passes, log in to your Docker Hub account in your browser. You will see your new flask-app repository with a latest tag.
5. You should see your image listed there!

### Step 9: Pull the image locally and run
Now, imagine you are a user or a server admin. You want to run the app that the CI pipeline just built.

1. **Pull your image:**
   ```bash
   docker pull <your-dockerhub-username>/flask-app:latest
   ```

2. **Run the container:**
   ```bash
   docker run -d -p 8080:5000 <your-dockerhub-username>/flask-app:latest
   ```
3. **Observe:** Open your browser and go to `localhost:8080`. You should see your "Hello from GitLab CI!" message.

### Step 10: Make a change and watch the automation
Let’s see the power of CI/CD.

1. Open `app.py` and change the version to `2.0.0`.
2. Push the change:
   ```bash
   git add app.py
   git commit -m "feat: update version to 2.0.0"
   git push origin main
   ```
3. **Observe:** GitLab will automatically start a new build. Once finished, run `docker pull` again on your machine, and the new version will be ready!

---

### Why this is "Better":
1.  **Environment Consistency:** By using a `Dockerfile`, your app runs exactly the same on your laptop, the GitLab runner, and the production server.
2.  **Automation:** You no longer manually build images. You just push code, and the **CI Pipeline** handles the heavy lifting.
3.  **Traceability:** Every code change is linked to a specific version of your container image.