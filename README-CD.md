# CEG 3120 Project 7 - Continuous Deployment

## Table of Contents

## Table of Contents

- [Project Overview](#project-overview)
  - [Tools and Technologies](#tools-and-technologies)
  - [CD Workflow Diagram](#cd-workflow-diagram)
- [Part 1 - Script a Refresh](#part-1---script-a-refresh)
  - [EC2 Instance Details](#ec2-instance-details)
  - [Security Group Configuration](#security-group-configuration)
  - [Docker Installation and Website Deployment](#docker-installation-and-website-deployment)
  - [Pulling and Running the Website](#pulling-and-running-the-website)
  - [Docker Refresh Script](#docker-refresh-script)
  - [Testing the Refresh Script](#testing-the-refresh-script)
  - [Testing the Restart Policy](#testing-the-restart-policy)
- [Part 2 - Webhook Listener](#part-2---webhook-listener)
  - [Installing Webhook](#installing-webhook)
  - [Hook Configuration](#hook-configuration)
  - [Generating the Webhook Secret](#generating-the-webhook-secret)
  - [Transferring the Configuration to EC2](#transferring-the-configuration-to-ec2)
  - [Starting the Webhook Listener](#starting-the-webhook-listener)
  - [Valid Signature Testing](#valid-signature-testing)
  - [Workflow Trigger](#workflow-trigger)
  - [Workflow Trigger Testing](#workflow-trigger-testing)
  - [Configuring Webhook as a Systemd Service](#configuring-webhook-as-a-systemd-service)
  - [Systemd Reboot Test](#systemd-reboot-test)
  - [Troubleshooting](#troubleshooting)
- [Part 3 - GitHub Webhook](#part-3---github-webhook)
  - [Security Group Configuration](#security-group-configuration-1)
  - [GitHub Webhook Configuration](#github-webhook-configuration)
  - [GitHub Webhook Connectivity Test](#github-webhook-connectivity-test)
  - [End-to-End CD Testing](#end-to-end-cd-testing)
  - [GitHub vs. Docker Hub Webhooks](#github-vs-docker-hub-webhooks)
- [Testing and Proof](#testing-and-proof)
- [References](#references)


## Project Overview

The goal of this project was to implement continuous deployment by building on the CI pipeline created in Project 6. This allows website changes to be automatically deployed to an EC2 instance without manually updating the Docker container.

When a new semantic version tag is pushed to GitHub, GitHub Actions builds and publishes the updated Docker image to Docker Hub. After the workflow completes successfully, GitHub sends a webhook request to the EC2 instance. The webhook listener validates the request and executes a Bash script that replaces the existing container with the updated image.

### Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Git | Track website and deployment configuration changes and manage version tags. |
| GitHub | Host the repository and send webhook events |
| GitHub Actions | Automatically build and publish Docker images. |
| Docker Hub | Store and distribute Docker images |
| AWS EC2 | Host the website and webhook listener |
| AWS Security Group | Control incoming network traffic |
| Docker | Run the website inside a container |
| Webhook (adnanh/webhook) | Receive and validate the GitHub webhook requests |
| Bash | Automate the Docker container replacement process |
| systemd | Manage the webhook listener and automatically start it after a reboot |
| OpenSSL | Generate the webhook secret and create signatures for testing |

I successfully tested the pipeline by changing the website background from blue back to black and pushing the `v1.2.0` tag. The website updated automatically without manual intervention.

### CD Workflow Diagram

![CD Workflow Diagram](images/CDdiagram.png)

The diagram above was created using Lucidchart and represents the completed CI/CD pipeline. Website changes are made locally in VS Code and pushed to GitHub.

The webhook listener runs as a systemd service on port 9000. After validating the HMAC-SHA256 signature and confirming the workflow completed successfully, it executes `refresh.sh`. The script replaces the Docker container, and the updated website is accessible through the Elastic IP.

## Part 1 - Script a Refresh

### EC2 Instance Details

For this project, I created an AWS EC2 instance to host the Akuma Fitness website using Docker.

I created the instance manually through the AWS EC2 console using the following configuration:

| Setting | Configuration |
| --- | --- |
| Instance Name | RAY-CD-SERVER |
| Operating System | Ubuntu Server 26.04 LTS |
| Instance Type | t2.medium |
| Storage | 30 GiB gp3 |
| Elastic IP | 184.198.77.240 |
| Security Group | Ray-CD-sg |

I associated an Elastic IP with the instance so webhook requests could be sent to a consistent address.

### Security Group Configuration

The security group Ray-CD-sg was created to control the connections reaching the EC2 instance.

| Port | Source | Purpose |
| --- | --- | --- |
| 22 | 184.58.98.82/32 | SSH access for Home |
| 22 | 162.155.233.46/32 | SSH access for Work |
| 22 | 130.108.0.0/16 | SSH access from Wright State |
| 80 | 0.0.0.0/0 | Public access to the website |
| 9000 | 184.58.98.82/32 | Webhook testing Home |
| 9000 | 162.155.233.46/32 | Webhook testing Work |

SSH was restricted to home, work, and Wright State. The project requires home and Wright State access, but I included work since I do a lot of schoolwork there.

Port 80 allows public access to the website, while port 9000 is used for webhook testing.

### Docker Installation and Website Deployment

After setting up the EC2 instance, I connected using SSH and installed Docker using the Ubuntu package manager.

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```
The `--now` flag starts Docker immediately while `enable` configures it to start automatically at boot. This combines two commands I used in previous projects.

I then added the `ubuntu` user to the Docker group so Docker commands could be run without `sudo`.

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

I verified this using `docker --version` and `docker ps` without `sudo`.

### Pulling and Running the Website

I pulled my Akuma Fitness image from Docker Hub using:

```bash
docker pull kan0sh1/akuma-fitness:latest
```
I started the website container with:

```bash
docker run -d --name akuma-fitness --restart always -p 80:80 kan0sh1/akuma-fitness:latest
```
- `-d` runs the container in the background.

- `--restart always` automatically restarts the container when needed.
- `-p 80:80` maps port 80 on the EC2 instance to port 80 inside the container.

The `-it` flag run the container interactively in a temrinal. This can be useful during testing and troubleshooting. The `-d` flag runs the container in the background. `-d` flag is used so the website can run without an attached terminal.

I verified the container was running using `docker ps` and confirmed the website loaded at `http://184.198.77.240`.

### Docker Refresh Script

I created [refresh.sh](deployment/refresh.sh) in the deployment folder to update the website container when a newer Docker image is available.

The script stops and removes the existing `akuma-fitness` container, pulls the latest image from Docker Hub, and starts a new container.

The `set -e` option stops the script if a command fails. The replacement container uses `--restart always`.

### Testing the Refresh Script

I created the script in VS Code, transferred it to the EC2 instance using `scp`, and made it executable using `chmod +x refresh.sh`.

Before running the script, I used `docker ps` to record the existing container ID.

I ran the script using `./refresh.sh`.

After running the script, I used `docker ps` again. The container ID had changed, confirming the old container was replaced.

I also verified that the website was still available at `http://184.198.77.240`.

### Testing the Restart Policy

To test the `--restart always` policy, I rebooted the EC2 instance using `sudo reboot`.

After reconnecting through SSH, I verified the container was running using `docker ps`.

I also confirmed the website still loaded in the browser.

## Part 2 - Webhook Listener

### Installing Webhook

I installed adnanh/webhook on my EC2 instance using the Ubuntu package manager.

```bash
sudo apt update
sudo apt install -y webhook
```
I verified the installation using:

```bash
webhook -version
```
The installed version was 2.8.0.

Webhook listens for HTTP requests and executes the refresh script when the trigger conditions are met.

### Hook Configuration

I created [hooks.json](deployment/hooks.json) in the deployment folder using VS Code.

The file uses the following settings:

| Setting | Purpose |
| --- | --- |
| id | Identifies the hook as `Redeploy-akuma` |
| execute-command | Executes refresh.sh |
| command-working-directory | Sets `/home/ubuntu` as the working directory |
| trigger-rule | Defines the conditions required to execute the script |
| payload-hmac-sha256 | Checks whether the incoming request signature is valid |
| X-Hub-Signature-256 | Identifies the header containing the signature |

The HMAC-SHA256 trigger rule prevents requests without a valid signature from executing the refresh script.

The repository version uses a placeholder instead of the actual secret.

### Generating the Webhook Secret

I generated a random secret from my local WSL terminal using OpenSSL.

```bash
openssl rand -hex 32
```
This generates a 64-character hexadecimal secret shared between GitHub and the webhook listener for signature verification.

I chose OpenSSL because it generates cryptographically secure random values, was already installed in my WSL environment, and provides hexadecimal output that is easy to include in JSON.

### Transferring the Configuration to EC2

I transferred the configuration file to the EC2 instance using SCP.

```bash
scp -i ~/vockey.pem deployment/hooks.json ubuntu@184.198.77.240:~/hooks.json
```
On the EC2 instance, I restricted file permissions to `600`:

```bash
chmod 600 hooks.json
```
This ensures that only the file owner is able to read or modify the file.

I replaced the placeholder on the EC2 instance with the generated secret. The actual secret was never included in the GitHub repository.

### Starting the Webhook Listener

I manually started the webhook listener to verify that the configuration file loaded.

```bash
webhook -hooks hooks.json -port 9000 -verbose
```
The `-hooks` option specifies the configuration file, `-port` specifies the listening port, and `-verbose` provides detailed logs for troubleshooting.

The configured webhook endpoint became:

`http://184.198.77.240:9000/hooks/Redeploy-akuma`
### Valid Signature Testing

I tested signature validation by simulating a GitHub request. The signed request procedure is shown under Workflow Trigger Testing.

### Workflow Trigger

The original configuration executed the refresh whenever a valid signature was received. I updated `hooks.json` to use an `and` rule requiring all of the following conditions:

- The HMAC-SHA256 signature is valid.
- The GitHub event is a `workflow_run`.
- The workflow action is `completed`.
- The workflow conclusion was `success`.
- The workflow name is `Build and push Docker image`.

I chose `workflow_run` instead of `push` because a push event could trigger the refresh before GitHub Actions finishes publishing the Docker image.

The existing CI workflow only runs when a version tag is pushed, which works well with this design.

### Workflow Trigger Testing

I tested the updated configuration by simulating failed and successful GitHub workflows.

The failed workflow was simulated using the payload:

```bash
PAYLOAD='{"action":"completed","workflow_run":{"name":"Build and push Docker image","conclusion":"failure"}}'
```
The webhook received the request but did not execute the refresh script because the trigger conditions were not met.

A successful payload was simulated:

```bash
PAYLOAD='{"action":"completed","workflow_run":{"name":"Build and push Docker image","conclusion":"success"}}'
```
For both tests, I entered my secret into a local shell variable:

```bash
read -rs SECRET
```
I generated a signature and sent a request for each payload using:

```bash
SIGNATURE=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "$SECRET" -hex | awk '{print $NF}')

curl -i -X POST -H "Content-Type: application/json" -H "X-GitHub-Event: workflow_run" -H "X-Hub-Signature-256: sha256=$SIGNATURE" -d "$PAYLOAD" http://localhost:9000/hooks/Redeploy-akuma
```
The successful workflow triggered the refresh script. I verified the container ID changed using `docker ps`.

After testing, I removed the local variables using:

```bash
unset SECRET SIGNATURE PAYLOAD
```
### Configuring Webhook as a Systemd Service

I created [webhook.service](deployment/webhook.service) so the webhook listener runs in the background and starts automatically when the EC2 instance boots.

The service is configured with:

- After=docker.service - Starts webhook after Docker.
- Requires=docker.service - Requires Docker to be started with the webhook service.
- User=ubuntu - Runs webhook using the Ubuntu user that has access to the Docker.
- ExecStart - Starts webhooks using hook configuration on port 9000 with verbose logging.
- Restart=on-failure - Restarts the service if it fails
- WantedBy=multi-user.target - Allows the service to start automatically during system boot.

I transferred the file from my local WSL terminal using:

```bash
scp -i ~/vockey.pem deployment/webhook.service ubuntu@184.198.77.240:~/webhook.service
```
On the EC2 instance, I copied the file to the systemd directory.

```bash
sudo cp webhook.service /etc/systemd/system/webhook.service
```
I then reloaded systemd and enabled the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now webhook.service
```

I verified the service was running using `systemctl status webhook.service`.

### Systemd Reboot Test

I rebooted the EC2 instance using `sudo reboot` to verify the webhook service would start automatically.

After reconnecting through SSH, I checked the webhook service and Docker container:

```bash
systemctl status webhook.service
docker ps
```

The webhook service was running without manual intervention. The `Redeploy-akuma` hook was loaded and listening on port 9000.

### Troubleshooting

During testing, the webhook returned an `exec format error` when attempting to execute `refresh.sh`.

I found an empty line before `#!/bin/bash` in `refresh.sh`. I removed it on the EC2 instance using `vim` and in the GitHub repository.

I repeated the test and confirmed the container ID changed, showing the webhook successfully executed the refresh script.

## Part 3 - GitHub Webhook

### Security Group Configuration

To allow GitHub to communicate with the webhook listener, I allowed inbound TCP traffic on port 9000 from GitHub’s published webhook IP ranges rather than opening it to all addresses. I obtained the ranges using the GitHub Meta API.

I then added the following inbound rules to the RAY-CD-sg.

| Protocol | Port | Source |
| --- | --- | --- |
| TCP | 9000 | 9.234.106.48/28 |
| TCP | 9000 | 9.234.98.160/28 |
| TCP | 9000 | 9.234.98.176/28 |
| TCP | 9000 | 192.30.252.0/22 |
| TCP | 9000 | 185.199.108.0/22 |
| TCP | 9000 | 140.82.112.0/20 |
| TCP | 9000 | 143.55.64.0/20 |

I only included IPv4 ranges because the instance uses an Elastic IPv4 address. While adding these I also removed my work IP as a 9000 port testing site.

### GitHub Webhook Configuration

I configured the webhook in the GitHub repository under **Settings > Webhooks**.

The webhook was configured with:

| Settings | Value |
| --- | --- |
| Payload URL | http://184.198.77.240:9000/hooks/Redeploy-akuma |
| Content Type | application/json |
| Secret | Generated OpenSSL secret saved securely |
| Event | Workflow runs |
| Active | Enabled |

I selected workflow run events so the hook could check for successful completion before executing the refresh script.

### GitHub Webhook Connectivity Test

The initial webhook delivery failed because the EC2 instance had shut down.

I also found that the original URL was missing `/hooks/`.

After correcting the URL, restarting the instance, and verifying the listener was running, I redelivered the GitHub ping.

I checked the service logs using `sudo journalctl -u webhook.service -n 15 --no-pager`.

The listener received the GitHub ping from `9.234.98.173` and returned an HTTP 200 response.

The ping did not meet the deployment trigger conditions, confirming GitHub could communicate with the instance without triggering a refresh.

### End-to-End CD Testing

To test continuous deployment, I changed the background color back to black in `web-content/style.css`. This provided a visible change to verify deployment.

Before deployment, I recorded the existing container ID using `docker ps`.

I committed and pushed the website changes using:

```bash
git add web-content/style.css
git commit -m "Update website background for testing"
git push origin main
```

The website did not update and no webhook was triggered, as expected without a version tag.

I then created and pushed a version tag to trigger the GitHub Actions workflow:

```bash
git tag -a v1.2.0 -m "CD Version Test"
git push origin v1.2.0
```

I monitored the webhook service using `sudo journalctl -u webhook.service -f`.

GitHub Actions built and pushed the updated Docker image. The webhook received several requests but did not trigger the refresh until all conditions were met.

The webhook automatically executed `/home/ubuntu/refresh.sh`, which replaced the container with the updated image from Docker Hub.

After deployment, I verified the container ID changed using `docker ps`. I then refreshed the website using `Ctrl+F5` and confirmed the background color had changed back to black.

### GitHub vs. Docker Hub Webhooks

Both GitHub and Docker Hub have webhooks that can be used to automate deployment.

| GitHub Webhooks | Docker Hub Webhooks |
| --- | --- |
| Can trigger based on GitHub Actions events. | Triggers when an image is pushed to a Docker Hub Repository. |
| Provides information about the workflow and its result | Provides information about the image repository and tag |
| Can filter for successful workflow completion | Can filter incoming payload based on image tag. |
| Configured through GitHub repository settings | Configured through Docker Hub repository settings. |

I chose GitHub webhooks because GitHub Actions was already configured in Project 6. Checking for successful workflow completion ensures the image has been published before the refresh script runs.

Docker Hub webhooks would also be a reasonable option. However, my workflow publishes multiple image tags, which could cause unnecessary refreshes without additional rules.

GitHub provides an HMAC-SHA256 signature that allows the receiver to verify the payload using a shared secret. Docker Hub provides image push notifications, but its documentation does not describe an equivalent signature. This was another reason I chose GitHub.

## Testing and Proof

![EC2 Instance & Security Group](images/EC2InstanceSG.png)

This screenshot shows the instance built and running, as well as, the inbound security group rules created for this instance.

![Website Running](images/InitialWebsiteConfirmation.png)

This screenshot shows the website running via the docker image at the EIP assigned to the EC2 instance.

![Docker without sudo](images/DockerWithoutSudo.png)

This screenshot shows the Docker version and Docker container running without the use of sudo

![Refresh Script](images/RefreshScript.png)

This screenshot shows the container ID changing after successful run of the refresh script.

![Restart In Action](images/DockerRestart.png)

Screenshot showing the Docker container restart policy works as intended.

![webhook loading](images/WebhookWorking.png)

Screenshot showing the webhook was able to be manually started and successfully loaded.

![Rejected Webhook](images/rejectedWebhook.png)

Screenshot showing a simulated webhook request rejected because it lacked a valid signature.

![Valid Signature](images/ValidSignature.png)

Screenshot showing the original signature validation test.

![GitHub Trigger Test Failure](images/gitHubRejection.png)

Shows the updated JSON refuses the refresh when the conditions are not met, in this case a failed build.

![Successful GitHub Trigger Test](images/SuccessfulGitHubTest.png)

Shows the webhook executing the refresh script when all trigger conditions are met.

![Webhook Secret](images/WebhookSecret.png)

This screenshot shows the secret is configured but also hidden so it is not available to the general public.

![Webhook Delivery](images/WebhookDelivery.png)

Shows the initial failed ping and the successful redelivery

![Incoming Ping](images/IncomingPing.png)

Screenshot showing the GitHub ping coming in and its successful 200 response

![Pre-Version test](images/PreversionTest.png)

A test of the website with the journalctl logs in real time. Did a commit without a versioning tag. Did not update the website.

![Successful v1.2.0](images/successfulversion.png)

Screenshot showing the webhook triggered deployment after the workflow conditions were met.

![Docker V1.2.0](images/DockerVersion.png)

Screenshot showing the updated Docker version after the webhook ran.

![Webhook Delivery Logs](images/WebhookDeliverylog.png)

Screenshot showing the webhook delivery success.

![PreWebhookDocker](images/PrewebhookDocker.png)

Screenshot showing the pre webhook run container ID.

![Post Webhook Docker](images/PostWebhookDocker.png)

Screenshot showing the container ID updated after the webhook ran.

![Updated website](images/webhookupdatedsite.png)

Screenshot showing the website was updated by the webhook update.

![Final Security Group](images/FinalSecurityGroupRules.png)

Screenshot showing the final security group rules for the project.

![Docker Reboot Verification](images/DockerReboot.png)

Screenshot showing the instance uptime after a reboot. Docker container is running with the uptime and the restart policy.

![WebhookReboot](images/WebhookReboot.png)

Screenshot showing the webhook service enabled and automatically starts after the EC2 isntance reboots. Also shows the hook loaded successfully.

![Failed Webhook Verification](images/FailedWebhook.png)

Screenshot showing that a webhook containing invalid signature is rejected. Logs show the signature validation failed. The Docker ID did not change verifying that the refresh script was not executed.

## References

- [Systemctl Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) - Provides a great overview of systemctl, this was used specifically to see the flag, --now, that combines systemctl enable and systemctl start.

- [Docker without sudo](https://docs.docker.com/engine/install/linux-postinstall) - Adding user to the Docker group so commands can run without sudo.

- [adnanh/webhook](https://github.com/adnanh/webhook) - Webhook repository. Shows how to install and configure webhook in an ubuntu instance.

- [Hook Definition Documentation](https://github.com/adnanh/webhook/blob/master/docs/Hook-Definition.md) - configure hook ID, executable scripts, working directory, and signature verification rules.

- [Webhook Command-line](https://github.com/adnanh/webhook/blob/master/docs/Webhook-Parameters.md) - command line options to start the listener

- [GitHub Validating Webhook Deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) - Understanding the HMAC-SHA256 signature.

- [OpenSSL - rand](https://docs.openssl.org/3.0/man1/openssl-rand/) - generating a random webhook secret.

- [GitHub Payloads and Webhook Events](https://docs.github.com/en/webhooks/webhook-events-and-payloads) - Helps understand how workflow completion, conclusions, and name parameters work.

- [Docker Hub Webhooks](https://docs.docker.com/docker-hub/repos/manage/webhooks) - Researching Docker Hub webhooks to compare against GitHub Webhooks.

- [Systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) - Service execution and restart behavior.

- [Systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) - Service dependencies and startup ordering.

- [Systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) - setting the user running the service.

- [GitHub Meta API](https://api.github.com/meta) - Gives the list of current GitHub IP addresses. Hooks appear towards the top of the list.

- [Creating Webhooks on GitHub](https://docs.github.com/en/webhooks/using-webhooks/creating-webhooks) - How to configure a repository webhook.

- [GitHub Redelivery of webhook](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks) - Redeliver a test webhook.

- [Lucidchart](https://lucidchart.com) - Used to create the architecture diagram to represent the project.

- [ChatGPT](https://chatgpt.com) - Used for the final formatting, grammar, and readability review of the README file. The original content and technical explanations were retained where possible. Also used to make a table of contents.
  - Prompt: "clean up this markdown. Clean up extra things that are unnecessary, but dont change the voice too singnificantly. Make the file an easy copy and paste markdown file"
  - Prompt: "generate a table of contents for this project" - Used after the formatting.