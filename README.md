# Badminton Ranked: Cloud-Native Matchmaking for a Weekly Drop-in Group

Badminton Ranked is a cloud-based web application for doubles matchmaking, score confirmation, player ratings, and match history.

## 1. Team Information

| Name | Student Number | Email |
|---|---|---|
| Molin Li | 1013212060 | molin.li@mail.utoronto.ca |
| Jason Wei | 1007064588 | qiancan.wei@mail.utoronto.ca |

## 2. Motivation

Jason regularly participates in a weekly badminton drop-in group. Players usually form teams based on who is available, which often leads to matches with large skill differences. There is also no consistent way to record match results or track individual improvement.

Since both of us enjoy competitive multiplayer games, we wanted to introduce a similar ranked matchmaking system to badminton. Players could find more balanced matches, receive ratings based on their results, and track their progress without needing someone to organize every game.

## 3. Objectives

Our goal was to build a self-service ranked matchmaking application for a weekly badminton group.

- Support player authentication and invite-code-based lobby access.
- Provide balanced 2v2 matchmaking through solo and duo queues.
- Support score submission, confirmation, and correction.
- Maintain player ratings, leaderboards, and match history.
- Provide near-real-time updates through HTTP polling.
- Implement containerization, persistent storage, Docker Swarm orchestration, monitoring, and security.

The application is designed for a single badminton group.

## 4. Technical Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | HTML5, CSS, Bootstrap 5.3.9, Vanilla JavaScript | Provides the player interface, leaderboard, match history, and admin dashboard. |
| Backend | Node.js 24, Express 5 | Handles HTTP requests, REST APIs, and application logic. |
| Database | PostgreSQL 17 | Stores player accounts, ratings, queue entries, and match records. |
| Database Client | node-postgres (pg) | Connects the backend to PostgreSQL and executes SQL queries. |
| Containerization | Docker | Packages the application and its dependencies into a consistent runtime environment. |
| Local Development | Docker Compose | Manages the application and database services for local development. |
| Orchestration | Docker Swarm | Manages service deployment, application replicas, load balancing, and task recovery. |
| Persistent Storage | Docker Named Volume and DigitalOcean Block Storage | Preserves database records independently of the container lifecycle. |
| Cloud Infrastructure | DigitalOcean Droplets | Hosts the two-node Docker Swarm cluster. |
| Reverse Proxy | Nginx | Forwards incoming HTTPS requests to the application. |
| HTTPS | Let's Encrypt and Certbot | Provides encrypted connections and certificate management. |
| Secret Management | Docker Swarm Secrets | Protects database credentials, admin credentials, invite codes, and the monitoring API token. |
| Real-Time Updates | HTTP Polling and Fetch API | Updates application information without requiring manual page refreshes. |
| Monitoring | DigitalOcean Monitoring API and Health Endpoints | Provides server resource metrics, application health, and database health information. |
| Version Control | Git and GitHub | Supports team collaboration, code reviews, and version management. |

## 5. Features

### 5.1 Application Features

#### Player Registration and Authentication

Players can register using their email address, password, display name, and starting rank. Bronze, Silver, and Gold correspond to initial ratings of 200, 400, and 600, respectively. Registered players can sign in and access the matchmaking lobby after verifying a six-digit invite code.

#### Solo and Duo Queue

Players can enter the solo queue individually or invite an online player to form a duo. A duo enters the queue only after the invited player accepts. Invitations expire after three minutes. Players can also cancel their queue entry before a match is created.

The backend checks whether a player is already invited, queued, or participating in an unfinished match to prevent conflicting actions.

#### Doubles Matchmaking

The matchmaking algorithm searches up to 12 of the oldest eligible queued parties. It uses backtracking to find a group of four players and compares possible team combinations based on their average ratings.

A match is created only when the difference between the two teams' average ratings is no greater than 50. Players who enter as a duo remain on the same team.

This approach provides a simple way to improve match balance while prioritizing earlier queue entries. However, it does not guarantee a globally optimal match across the entire queue.

#### Score Submission and Confirmation

After a match, a player can submit the final score. A player from the opposing team must confirm the score before ratings are updated.

If the opposing team disagrees, they can submit a corrected score for further review. This process continues until both teams agree on the result.

The match progresses through four possible states: active, pending confirmation, pending correction, and completed.

#### Rating System and Leaderboard

The application uses an Elo-based rating system with a K-factor of 32. The expected result is calculated using the average ratings of the two teams.

The expected winning probability is:

E = 1 / (1 + 10^((R_opponent - R_team) / 400))

Each player's updated rating is calculated as:

R_new = R_old + 32(S - E)

Here, S is 1 for a win and 0 for a loss. The updated rating is rounded to an integer and cannot fall below zero.

Match-based rating updates occur only after score confirmation. Administrators can also manually adjust player ratings through the admin dashboard. The leaderboard displays players in descending order of their current ratings.

#### Match History

Players can view the 10 most recent completed matches, including the team members, final scores, completion time, and individual ratings before and after each match.

#### Admin Dashboard

Administrators can:

- View the current queue length and unfinished matches.
- View and modify player ratings.
- Check application and database health.
- Monitor resource usage on both Droplets.
- Configure the lobby invite code before player registration.
- Reset player accounts and associated match data when necessary.

Administrative operations require a valid admin session token.

### 5.2 Cloud Computing Features

#### Containerization

The Node.js backend and frontend assets are packaged into a single Docker image using `node:24-alpine`. Dependencies are installed with `npm ci --omit=dev`, and the application runs as a non-root user.

Docker Compose manages the app and PostgreSQL 17 containers locally. The app connects to PostgreSQL through the service name `db` and starts after the database readiness check passes.

#### Stateful Persistence

PostgreSQL stores player accounts, sessions, queue entries, invitations, match results, and rating history.

Local development uses the `postgres_data` named volume. Cloud deployment uses a bind mount backed by DigitalOcean Block Storage. Both preserve database records across container recreation as long as the underlying storage is retained.

Both environments use `database/init.sql` to initialize the database.

#### Orchestration and Replication

Docker Swarm manages two DigitalOcean Droplets: one manager and one worker. The app service runs two replicas, with a maximum of one replica per node. Swarm's ingress routing mesh distributes requests across the replicas.

Both replicas share PostgreSQL, including player and admin sessions, so sticky sessions are unnecessary.

PostgreSQL runs as a single replica on the manager node, where the persistent volume is mounted. Application replication improves availability, but the database and manager node remain potential single points of failure.

#### Data Consistency and Concurrency Control

The backend uses PostgreSQL transactions and `pg_advisory_xact_lock()` to serialize critical lobby operations across application replicas.

During score confirmation, `SELECT FOR UPDATE` locks the relevant match and player records. Failed transactions are rolled back.

A partial unique index prevents players from joining multiple unfinished matches, while match status validation prevents duplicate rating updates.

The shared advisory lock simplifies concurrency control but limits scalability under heavier workloads.

#### Monitoring and Observability

The application provides two health endpoints:

- `/health`: checks application availability.
- `/db-health`: verifies PostgreSQL connectivity through a SQL query.

Docker Swarm uses `/health` to monitor application containers.

The admin dashboard displays CPU, memory, root filesystem disk usage, and inbound/outbound network traffic for both Droplets.

The backend uses `monitoring.js` to retrieve the last 10 minutes of DigitalOcean monitoring data through parallel API requests and process the latest available values.

The dashboard requests resource metrics every 60 seconds and refreshes queue length and current matches every two seconds. Metric freshness depends on DigitalOcean's available data.

#### Real-Time Functionality

We replaced the proposed WebSocket implementation with HTTP polling.

The frontend sends a presence heartbeat and requests the latest lobby state every two seconds when no user action is in progress. The backend queries PostgreSQL and returns the current invitations, queue, and match information.

The frontend updates the interface without a page refresh, prevents overlapping polling requests, and preserves score input. When a match is completed, the player's rating and leaderboard are refreshed automatically.

Polling simplifies multi-replica communication but generates repeated requests and introduces a short update delay.

#### Security Enhancements

- **Password hashing:** Player passwords are processed using scrypt with randomly generated salts.
- **Session management:** Player and admin session token hashes are stored in PostgreSQL with an eight-hour expiration.
- **Authentication and authorization:** Players use HttpOnly and SameSite cookies, with Secure enabled in production. Admin requests use bearer tokens verified by middleware.
- **Lobby access:** Players must verify a six-digit invite code before joining the queue.
- **Docker Secrets:** Swarm provides the database password, admin password, initial invite code, and DigitalOcean API token to the required services. The initial invite code is stored in `lobby_settings` during database initialization.
- **HTTPS:** Nginx terminates HTTPS using a Let's Encrypt certificate managed by Certbot and redirects HTTP requests to HTTPS.
- **Firewall:** Public access to port 3000 must be restricted so that external traffic goes through Nginx.

The application has not undergone a comprehensive security audit.

## 6. User Guide

### 6.1 Player Guide

#### Step 1: Register an Account

1. Open the application homepage.
2. Enter your email address, password, and display name.
3. Select a starting rank: Bronze (200), Silver (400), or Gold (600).
4. Click Register to create your account.

#### Step 2: Sign In and Access the Lobby

1. Sign in using your registered email address and password.
2. Enter the six-digit invite code provided by the administrator.
3. Click Verify code to access the matchmaking queue.

#### Step 3: Join the Matchmaking Queue

Players can choose between two queue modes:

- Solo Queue: Join individually and wait for the system to match you with three other players.
- Duo Queue: Select an online teammate and send an invitation. Both players must verify the lobby invite code before the duo can enter the queue.

To test matchmaking, use four registered player accounts in separate browser sessions with similar ratings.

Players can click Cancel Queue to leave the queue before a match is created.

#### Step 4: Play the Match

Once matched, check the displayed teams and play the badminton match.

#### Step 5: Submit and Confirm the Score

1. After the match, enter your team's score and the opposing team's score.
2. Click Submit score.
3. A player from the opposing team reviews the submitted result.
4. Click Agree to confirm the score or Dispute to submit a corrected score.
5. If a correction is submitted, the other team must review it again.

Player ratings are updated only after the result is confirmed.

#### Step 6: View Rankings and Match History

The leaderboard and the player's rating update after match completion.

Click Match History to view the 10 most recent completed matches and rating changes.

#### Testing with Multiple Players

To test the complete matchmaking workflow:

1. Register four test player accounts with similar starting ratings.
2. Sign in to each account using a separate browser session.
3. Verify the lobby invite code for all four players.
4. Join the solo or duo queue to create a doubles match.
5. Submit a score and confirm it using an opposing player's account.
6. Check the updated ratings, leaderboard, and match history.

Separate devices, browsers, browser profiles, or private browsing sessions can be used to maintain independent player sessions.

### 6.2 Administrator Guide

The administrator dashboard can be accessed by adding /admin to the application URL.

1. Enter the administrator password to sign in.
2. Check the application and database health status.
3. View the current queue length and unfinished matches.
4. Monitor CPU, memory, disk, and network usage on both cloud nodes.
5. Modify individual player ratings when necessary.
6. Configure the six-digit lobby invite code before any player accounts are registered.

The administrator can also reset all player accounts and associated match data using the player deletion function. This operation is permanent and should only be used when a complete reset is required.

## 7. Development Guide

### 7.1 Prerequisites

The following tools are required to run the application locally:

- Git
- Docker Engine or Docker Desktop
- Docker Compose V2
- A web browser

Node.js and PostgreSQL do not need to be installed separately on the host machine because both run inside Docker containers.

Cloud deployment additionally requires two DigitalOcean Droplets, Docker Swarm, DigitalOcean Block Storage, Nginx, and Certbot.

### 7.2 Local Development

#### Clone the Repository

Clone this repository and navigate to its root directory.

```bash
git clone https://github.com/Jassoonk/ECE1779BadmintonRanked.git
cd ECE1779BadmintonRanked
```

#### Configure Environment Variables

Create a `.env` file in the repository root using your own administrator password and six-digit invite code:

```dotenv
ADMIN_PASSWORD=your-admin-password
INITIAL_INVITE_CODE=your-preset-invite-code
```

The DigitalOcean API token is optional for local development. It is required only when retrieving DigitalOcean monitoring metrics.

```dotenv
DO_API_TOKEN=your-digitalocean-api-token
```

Do not commit the `.env` file or actual credentials to GitHub.

#### Build and Start the Application

With Docker running, execute:

```bash
docker compose up -d --build --wait
```

The database schema is initialized automatically from `database/init.sql` when the database volume is empty.

#### Access the Application

Player interface:

http://localhost:3000

Administrator dashboard:

http://localhost:3000/admin

#### Verify the Local Deployment

Check the container status:

```bash
docker compose ps
```

Check application health:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{"status":"ok"}
```

Check database health:

```bash
curl http://localhost:3000/db-health
```

Expected response:

```json
{"status":"ok","database":"connected"}
```

View application and database logs:

```bash
docker compose logs app
docker compose logs db
```

#### Stop and Restart the Application

Stop and remove the containers:

```bash
docker compose down
```

Restart the application:

```bash
docker compose up -d --build --wait
```

PostgreSQL data is retained in the named volume across container recreation.

Do not use `docker compose down -v` unless a complete database reset is intended, because this command removes the persistent database volume.

### 7.3 Cloud Infrastructure

The production environment is deployed on DigitalOcean using a two-node Docker Swarm cluster.

| Component | Configuration |
|---|---|
| Manager Node | badminton-manager |
| Worker Node | badminton-worker |
| Operating System | Ubuntu |
| Stack Name | badminton_ranked |
| Application Image | badminton-ranked:demo-ready |
| Application Replicas | 2 |
| PostgreSQL Replicas | 1 |
| Persistent Storage | 10 GB DigitalOcean Block Storage |
| Volume Filesystem | ext4 |
| Volume Mount Point | /mnt/badminton_data |
| Database Data Directory | /mnt/badminton_data/postgres-demo |
| Application Port | 3000 |
| Public HTTP Port | 80 |
| Public HTTPS Port | 443 |

### 7.4 Docker Swarm Deployment

The following steps describe how to reproduce the cloud deployment on a new environment.

#### Step 1: Prepare the Cloud Nodes

Create two Ubuntu Droplets on DigitalOcean and install Docker Engine on both nodes.

Configure their hostnames as follows:

- Manager: badminton-manager
- Worker: badminton-worker

The manager hostname must match the database placement constraint in stack.yaml.

Configure the firewall to allow SSH from trusted sources, public HTTP and HTTPS traffic, and the required Swarm communication between trusted cluster nodes.

Docker Swarm requires TCP port 2377, TCP and UDP port 7946, and UDP port 4789 for cluster communication. These ports should not be exposed to untrusted public traffic.

Restrict public access to port 3000 so that users access the application through Nginx.

#### Step 2: Initialize Docker Swarm

On the manager node, initialize Swarm using its private IP address:

```bash
docker swarm init --advertise-addr <manager-private-ip>
```

Retrieve the worker join command:

```bash
docker swarm join-token worker
```

Run the generated join command on the worker node.

Verify the cluster from the manager:

```bash
docker node ls
```

Both nodes should show Ready and Active.

#### Step 3: Prepare Persistent Storage

Create and attach a DigitalOcean Block Storage Volume to the manager Droplet.

Configure the volume to use the ext4 filesystem and mount it at:

```text
/mnt/badminton_data
```

Verify that the volume is mounted:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
mountpoint /mnt/badminton_data
```

Only after confirming that the volume is mounted, create the database data directory:

```bash
sudo mkdir -p /mnt/badminton_data/postgres-demo
```

The database service bind-mounts this directory to /var/lib/postgresql/data inside the PostgreSQL container.

The volume should remain mounted across host restarts.

#### Step 4: Configure Monitoring
Clone the repository on both nodes and ensure that both use the same source code revision.

The monitoring backend retrieves metrics for the manager and worker Droplets using their DigitalOcean Droplet IDs.

For a new deployment, update the two Droplet IDs in the /admin/monitoring route in app.js before building the application image on both nodes.

DigitalOcean Monitoring must be enabled on both Droplets, and the API token must have the required monitoring permissions.

#### Step 5: Prepare the Application Image

From the repository root on each node, build the application image:

```bash
docker build -t badminton-ranked:demo-ready .
```

Verify that the image is available on both nodes:

```bash
docker image ls badminton-ranked
```

For this small two-node cluster, the application image can be built locally on both nodes without requiring a separate container registry.

#### Step 6: Create Docker Secrets

The Swarm deployment requires four external secrets:

| Secret Name | Purpose |
|---|---|
| badminton_admin_password | Administrator authentication |
| badminton_db_password | PostgreSQL authentication |
| badminton_invite_code | Initial six-digit lobby invite code |
| do_api_token | DigitalOcean Monitoring API access |

Prepare a separate file for each credential outside the Git repository. Restrict access to these files and do not commit them to version control.

On the manager node, create the secrets using the credential files:

```bash
docker secret create badminton_admin_password /secure/path/admin_password
docker secret create badminton_db_password /secure/path/db_password
docker secret create badminton_invite_code /secure/path/invite_code
docker secret create do_api_token /secure/path/do_api_token
```

Replace the example file paths with the actual secure credential file locations.

Verify that all four secrets exist:

```bash
docker secret ls
```

These commands are intended for a new deployment. Existing secrets do not need to be recreated.

#### Step 7: Deploy the Stack

On the manager node, navigate to the repository root and configure the deployment variables:

```bash
export APP_IMAGE=badminton-ranked:demo-ready
export DB_DATA_DIR=/mnt/badminton_data/postgres-demo
```

Deploy the application:

```bash
docker stack deploy --resolve-image never -c stack.yaml badminton_ranked
```

#### Step 8: Verify the Deployment

Check the deployed stack and services:

```bash
docker stack ls
docker service ls
```

Check application replica placement:

```bash
docker service ps badminton_ranked_app
```

Check database placement:

```bash
docker service ps badminton_ranked_db
```

Verify the database storage configuration:

```bash
docker service inspect badminton_ranked_db --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}'
```

### 7.5 HTTPS Configuration

After deploying the Docker Swarm stack, configure HTTPS on the manager Droplet. Allow inbound TCP ports 80 and 443. Run the following commands from the repository root in the same SSH session.

```bash
sudo apt update && sudo apt install -y nginx snapd
sudo snap install --classic certbot
read -rp 'Droplet public IPv4 address: ' PUBLIC_IP
sudo mkdir -p /var/www/certbot/.well-known/acme-challenge

sudo tee /etc/nginx/sites-available/badminton >/dev/null <<EOF
server {
    listen 80;
    server_name $PUBLIC_IP;

    # Serve the validation files Certbot writes before HTTPS is available.
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
}
EOF

sudo ln -sfn /etc/nginx/sites-available/badminton /etc/nginx/sites-enabled/badminton
sudo nginx -t && sudo systemctl reload nginx
```

Request the certificate:

```bash
sudo /snap/bin/certbot certonly --cert-name badminton-ip \
  --preferred-profile shortlived --webroot --webroot-path /var/www/certbot \
  --ip-address "$PUBLIC_IP" --deploy-hook 'systemctl reload nginx'
```

After Certbot succeeds, install the HTTPS config with your public IP:

```bash
sed "s/143\.110\.209\.50/$PUBLIC_IP/g" nginx/badminton.conf |
  sudo tee /etc/nginx/sites-available/badminton >/dev/null
sudo nginx -t && sudo systemctl reload nginx
systemctl list-timers --all '*certbot*'
```

Open `https://YOUR_DROPLET_IP` using your public IP.

## 8. Deployment Information

- Live Application: https://143.110.209.50
- Admin Dashboard: https://143.110.209.50/admin
- Application Health: https://143.110.209.50/health
- Database Health: https://143.110.209.50/db-health

The application is deployed on DigitalOcean using Docker Swarm and Nginx with HTTPS.

The deployment will remain online throughout the grading period. The credentials required for testing the currently deployed application and administrator features are sent to TA.

## 9. AI Assistance & Verification

We used Codex throughout the project to help us make design decisions, write code snippets, and debug issues. One area where it helped was deciding how to keep players signed in after they refreshed the page. A player might refresh the lobby while waiting for a match, or their phone might go into sleep mode while they are playing. When they return to the site to submit their score, we wanted them to be able to pick up where they left off without entering their email and password again.

We used Codex to compare a few ways of handling this. Keeping the player’s login state in a JavaScript variable was simple, but refreshing the page would clear it. Browser storage was another option. Both sessionStorage and localStorage survive a refresh, but storing a session token there would require our frontend code to read it and attach it to requests. We chose an HttpOnly cookie because the browser can send it with requests to our application automatically, while JavaScript on the page cannot read the token. This also meant the lobby, leaderboard, and match history could use the same sign-in flow.

One mistake in the AI output was the suggested 24-hour session lifetime. A full day would have solved the immediate problem of staying signed in after a refresh, but it was longer than our use case called for. For example, a player who signed in on a borrowed device for an evening game could still have an active session there the following afternoon. We chose eight hours because that covers a drop-in session and gives players enough time to look at leaderboard rankings after the drop-in session. We applied that limit to both the browser cookie and the session record in PostgreSQL. This way, the backend also enforces the cutoff when it receives a request.

We verified the sign-in flow locally by deploying the application and PostgreSQL with Docker Compose and opening the site at localhost:3000. We signed in with a player account, refreshed the page, and checked that the application still recognized the player. Refreshing was important because a successful sign-in alone only showed that the server accepted the credentials. Reloading the page also exercised the code that restores the player’s session after the browser clears the page’s JavaScript state.

We then compared the generated code with documentation on session cookies. We traced how the server sets the cookie at sign-in, stores a hash of the token in PostgreSQL, and checks the token and its expiration on later requests. The browser test confirmed the behavior players would see. Reading the code let us check details that a quick refresh could not establish, including the HttpOnly setting and whether the cookie and database record used the same eight-hour lifetime. See first example in ai-session.md for the original suggestion.

## 10. Individual Contributions

Our original plan was for Molin to focus on the backend and database, and for Jason to focus on the frontend and deployment. During development, Molin also worked on monitoring and the final report.

### Molin Li (MolinLi424)

- Set up the PostgreSQL database and implemented the player registration API (PR #3 and #4).
- Developed the ranked matchmaking functionality and queue management logic (PR #8).
- Implemented doubles score submission, confirmation workflow, and score correction functionality (PR #12).
- Developed the match history feature to display completed matches and player rating changes (commit 4b6422c).
- Integrated the DigitalOcean Monitoring API into the application and added resource usage metrics and real-time queue length monitoring to the admin dashboard (PR #23).
- Corrected the Docker Swarm monitoring secret configuration and improved code documentation (PR #24).
- Prepared the main sections of the final report, including technical architecture, application features, user instructions, development procedures, and cloud deployment documentation (PR #25).
- Participated in system integration, deployment verification, and technical demonstration preparation.

### Jason Wei (Jassoonk)

- Set up the initial project, created the first frontend page, and tested GitHub branch protection rules (commit b8a3d1c and PRs #1 and #2).
- Implemented the player registration interface, starting rank selection, and player sign-in functionality (PR #5 and #7).
- Developed the admin dashboard, application and database health checks, and player rating management features (PR #9 and #13).
- Improved polling frequency, implemented lobby invite code verification, and contributed to code documentation (PR #10 and #11).
- Improved the score submission interface and overall user experience (PR #15).
- Added current match and score submission information to the admin dashboard (PR #16).
- Adapted administrator authentication for a multi-replica environment and moved sensitive configuration outside the application source code (PR #17).
- Integrated the match history page into the main user interface (PR #19).
- Configured Nginx reverse proxy, HTTPS, and certificate management using Certbot (PR #20 and #21).
- Implemented the two-node Docker Swarm deployment with application replication, persistent storage, and file-based Docker Secrets (PR #22).

### Shared Contributions

Both team members contributed to project planning, frontend-backend integration, technical discussions, debugging, code reviews, testing, and presentation preparation.

The team worked through GitHub branches and pull requests to integrate individual contributions into the main branch.

## 11. Lessons Learned and Concluding Remarks

### Lessons Learned

#### Local Development and Cloud Deployment

We started with Docker Compose because it was similar to what we had used in the course assignments. Moving the application to Docker Swarm introduced additional requirements, including node configuration, service placement, shared database access, and secret management.

We also learned the difference between storing data inside a container and storing it on a separate volume. Our local database uses a Docker named volume, while the deployed database uses a 10 GB DigitalOcean volume mounted on the manager node.

#### Real-Time Updates

Our original plan was to use Socket.IO for real-time communication. During development, we switched to HTTP polling to simplify communication between the frontend and multiple backend replicas.

We changed the lobby refresh interval from 10 seconds to 2 seconds to make the interface more responsive. However, we kept the monitoring refresh interval at 60 seconds because resource metrics do not need to be requested as frequently as matchmaking information.

#### Docker Secrets and Monitoring

One issue we encountered was the configuration of the DigitalOcean API token. The application service needed access to the token because monitoring.js sends requests to the DigitalOcean API. The database service did not need it.

We corrected the secret configuration in stack.yaml and redeployed the services. This helped us understand that Docker Secrets are assigned to individual services rather than automatically shared across all containers.

We also learned that separate application and database health checks are useful because the application server can still respond even when its database connection is unavailable.

#### System Maintenance and Collaboration

While checking our deployment, we used docker node ls and docker service ps to confirm that both nodes were active and that the application replicas were running on different nodes.

We also checked the HTTPS certificate and its renewal timer. This showed us that keeping a deployed application running involves more than starting containers.

Throughout the project, we used separate GitHub branches and pull requests to combine our work. Branch protection required another team member to review changes before they could be merged into main.

### Limitations

- PostgreSQL runs on a single node, so database failure can affect the entire application.
- The fixed rating difference of 50 may increase matchmaking waiting times.
- HTTP polling generates repeated requests even when no information has changed.
- The shared database lock may become a bottleneck with a much larger number of users.
- The monitoring code uses hardcoded Droplet IDs.
- The application has not undergone extensive load testing or a full security audit.

### Concluding Remarks

We built a ranked badminton matchmaking application using the cloud computing concepts learned in ECE1779.

We will deploy and test this application in a real-world badminton drop-in session in the near future.

Future improvements would focus on matchmaking and rating update algorithms, UI/UX, and security against cyber attacks.

## Video Demo

[Watch the Badminton Ranked Video Demo](https://youtu.be/8PRmJujwhzA)
