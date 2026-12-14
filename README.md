# Jenkins Remoting Project

A Jenkins controller running in Docker, with a separate remote agent connected through Jenkins Remoting. The controller does not run builds itself, so every job runs on the agent. This shows how build load can be distributed across machines and how node isolation improves security.

## Project Structure

```
jenkins-remoting/
├── docker-compose.yml
├── README.md
└── screenshots/
```

## Architecture

```
 Browser (localhost:8081)
          |
   [ Jenkins controller ]  <-- 0 executors, only schedules jobs
          |
   WebSocket (Jenkins Remoting)
          |
   [ Linux-agent container ]  <-- label: linux-agent, runs the builds
```

Both containers share a Docker network called `jenkins-net`.

## Prerequisites

- Docker Desktop installed and running

## 1. Start the Jenkins Controller

`docker-compose.yml`:

```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    ports:
      - "8081:8080"
    volumes:
      - jenkins_home:/var/jenkins_home
    networks: [jenkins-net]

volumes:
  jenkins_home:

networks:
  jenkins-net:
    name: jenkins-net
```

```bash
docker compose up -d
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Open `http://localhost:8081`, unlock Jenkins with the password, install the suggested plugins and create an admin user.

![Jenkins dashboard](screenshots/01-dashboard.png)

## 2. Isolate the Controller

The built-in node was set to **0 executors** (Manage Jenkins → Nodes → Built-In Node → Configure). The controller now only schedules work. It never runs build code, which protects it from untrusted or faulty jobs.

![Built-in node with 0 executors](screenshots/02-controller-isolated.png)

## 3. Create the Remote Agent Node

Manage Jenkins → Nodes → New Node:

| Setting | Value |
|---------|-------|
| Name | `Linux-agent` |
| Type | Permanent Agent |
| Remote root directory | `/home/jenkins/agent` |
| Labels | `linux-agent` |
| Usage | Only build jobs with label expressions matching this node |
| Launch method | Launch agent by connecting it to the controller |

## 4. Connect the Agent (Jenkins Remoting)

The agent runs in its own container and connects to the controller over a WebSocket. The node's secret is passed in through a variable so it never appears in this repository.

```bash
docker run -d --name linux-agent --network jenkins-net \
  jenkins/inbound-agent \
  -url http://jenkins:8080 -webSocket \
  -secret $secret -name "Linux-agent" -workDir /home/jenkins/agent
```

Check the connection:

```bash
docker logs linux-agent
```

The log ends with `WebSocket connection open` and `Connected`.

![Agent logs](screenshots/03-agent-logs.png)
![Agent connected](screenshots/04-agent-connected.png)

## 5. Run a Job on the Remote Agent

A pipeline job named `agent-test` is restricted to the agent by its label:

```groovy
pipeline {
  agent { label 'linux-agent' }
  stages {
    stage('Info') {
      steps {
        sh 'hostname && uname -m && whoami'
        sh 'echo Running on a remote Jenkins agent'
      }
    }
  }
}
```

The console output shows the job ran on the agent container (its hostname is the container ID), on `x86_64`, as the unprivileged `jenkins` user, and finished with `SUCCESS`.

![Job console output](screenshots/05-job-console.png)

## Security Points

- **Node isolation:** the controller has 0 executors, so builds cannot run on it.
- **Unique secret per agent:** an agent can only connect with its own secret.
- **Unprivileged user:** builds run as the `jenkins` user, not root.
- **No exposed agent port:** the agent connects through the existing web port with WebSocket, and talks to the controller over a private Docker network.
- **No secrets in Git:** the agent secret and the admin password are not stored in this repository.

## Problems I ran into and how I fixed them

| Problem | Cause | Fix |
|---------|-------|-----|
| Agent container started but never connected | I ran the command with the placeholder `PASTE_SECRET` instead of the real secret | Removed the container and ran it again with the real secret |
| PowerShell `Unexpected token` error when saving the secret | The copied text included `-name`, `-webSocket` and other flags | Copied only the secret string |
| Job stuck on "There are no nodes with the label 'linux-agent'" | The node was connected but had no label | Added the label `linux-agent` in the node's Configure page |
| Agent could not reach `localhost:8081` | `localhost` inside the agent container is the container itself | Used the controller's container name, `http://jenkins:8080`, on the shared Docker network |

## Clean Up

```bash
docker rm -f linux-agent
docker compose down
```

Use `docker compose down -v` to also delete the Jenkins data.

## What I Learned

- How a Jenkins controller and agents are separated
- How Jenkins Remoting connects an agent to the controller over WebSocket
- How labels decide which node runs a job
- How node isolation reduces risk by keeping builds off the controller
