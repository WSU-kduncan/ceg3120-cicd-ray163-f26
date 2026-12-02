# CEG 3120 Project 7 - Continuous Deployment

## Project Overview

The goal of this project was to implement continuous deployment by building on the CI pipeline created in Project 6. This allows changes to the website to be automatically deployed to an EC2 instance without manually updating the Docker container.

When a new semantic version tag is pushed to GitHub, GitHub actions builds and publishes the updated Docker image to Docker Hub. After the workflow is completed successfully, GitHub sends a webhook request to the EC2 instance. The webhook listener validates the request and executes a Bash script that replaces the existing Docker container with the newly updated image.

### Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Git | Track website and deployment configuration changes and manage version tags. |
| GitHub | Host the respository and send webhook events |
| GitHub Actions | Automatically build and publish Docker images. |
| Docker Hub | Store and distribute Docker images |
| AWS EC2 | Host the website and webhook listener |
| AWS Security Group | Control incoming network traffc |
| Docker | Run the website inside a container |
| Webhook (adnanh/webhook) | Receive and validate the GitHub webhook requests |
| Bash | Automate the Docker container replacement process |
| systemd | Manage the webhook listener and automatically start it after a reboot |
| OpenSSL | Generate the webhook secret and create signatures for testing |

The final completed pipeline was successfully tested by changing the background color from the blue it was updated to in project 6 back to black. By tagging it with `v1.2.0` and pushing it to the repository the website was automatically updated without manual interventions.

### CD Workflow Diagram

![CD Workflow Diagram](images/CDdiagram.png)

The diagram above was created using Lucidchart and represents the completed CI/CD pipeline implemented during this project. Website changes are made locally in VS Code and pushed to GitHub. When a new version tag is pushed, GitHub Actions build and publish the updated Docker image to Docker Hub. After the workflow completes successfully GitHub uses a webhook request.

The webhook listener runs as a systemd service and receives requests on port 9000. After validating the HMAC-SHA256 signature and seeing the workflow completed successfully, the listener calls and runs the refresh.sh script. The script stops and removes the old Docker container. It then pulls the latest image from Docker Hub and starts the new container. The updated website is then viewable to the internet through the Elastic IP. 

## Part 1 - Script a Refresh

### EC2 Instance Details

For this project, I created an AWS EC2 instance to host Akuma Fitness website using Docker. 

The instance was created manually through the AWS EC2 Console using this configuration

| Setting | Configuration |
| --- | --- |
| Instance Name | RAY-CD-SERVER |
| Operating System | Ubuntu Server 26.04 LTS |
| Instance Type | t2.medium |
| Storage | 30 GiB gp3 |
| Elastic IP | 184.198.77.240 |
| Security Group | Ray-CD-sg |

An Elastic IP was allocated and associated to create a consistent IP address. This will allow webhooks to be sent to the same address.

### Security Group Configuration

The security group Ray-CD-sg was created to control the connections reaching the EC2 instance.

| Port | Source | Purpose |
| --- | --- | --- |
| 22 | 184.58.98.82/32 | SSH access for Home |
| 22 | 168.155.233.46/32 | SSH access for Work |
| 22 | 130.108.0.0/16 | SSH access from Wright State |
| 80 | 0.0.0.0/0 | Public access to the website |
| 9000 | 184.58.98.82/32 | Webhook testing Home |
| 9000 | 162.155.233.46/32 | Webhook testing Work |

SSH was restricted to prevent unauthorized remote access. The project specifically calls for home and wright state, I included work as well since I do a lot of schoolwork while at work.

Port 80 allows the website to be accessed publicly.

Port 9000 is reserved for webhook testing as defined by the project.

### Docker Installation and Website Deployment

After the EC2 instance is set up, I connected to the server using SSH and installed Docker using the Ubuntu Package manager.

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```
The `--now flag` configures Docker to start automatically at boot and starts Docker immediately. This flag prevents needing the two commands utilized in my previous projects. 

I then added Ubuntu to the Docker group so Docker commands can be ran without the need of sudo.

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

This command was verified by using the commands `docker --version` and `docker ps`. Both commands loaded without requiring sudo.

### Pulling and Running the Website

I pulled my Akuma Fitness Image from DockerHub using:

`docker pull kan0sh1/akuma-fitness:latest`

I started the website container with:

`docker run -d --name akuma-fitness --restart always -p 80:80 kan0sh1/akuma-fitness:latest`

- `-d` tells the container to run in the background. Since this container is designed to host a website, detached mode is the best option as opposed to an interactive terminal session(`-it`).

- `--restart always` tells Docker to automatically restart the container if it stops or when Docker restarts. Port 80 from the EC2 instance is mapped to port 80 inside the container so visitors can access the Apache web server.

I verified it was running with `docker ps` which showed the container running. Opening the EIP `184.198.77.240` in my browser found the website loaded successfully, meaning all aspects of the container and security group applicable to this point were working as intended.

### Docker Refresh Script

A script called [refresh.sh](deployment/refresh.sh) was created and placed in the deployment folder. This script updates the website container when a newer Docker image is available. 

The script stops and removes the existing akuma-fitness container. It then pulls the latest image from DockerHub and starts a new container.

The `set -e` flag was used so the script will stop if a command fails. The replacment container uses --restart always so Docker will automatically restart when needed. 

### Testing the Refresh Script

The script was created in VS Code and trasnferred to EC2 instance using scp. After making the script executable, `chmod +x`, it was tested manually. 

Using docker ps I was able to see the existing container ID. 

Run the script with `./refresh.sh`

After running the script I ran `docker ps` again to see and compare the container ID. Comparing the two found it had changed, which confirms the old container was removed and new one was created. 

I then verified that the Akuma Fitness website was still available. http://184.198.77.240 in the broweser.

This verified the script could replace the container succesfully. 

### Testing the Restart Policy

The website container was configured with `--restart always` option so that Dcker would automatically restart when the EC2 instance was rebooted. 

This was an easy test, using `sudo reboot`, I waited for the instance to restart. After which time, I was able to reconnect through SSH and verify the container was running using `docker ps`.

With the container still running after the reboot, I also confirmed the site was still loading in the browser.

## Part 2 - Webhook Listener

### Installing Webhook

I installed adnanh/webhook on my EC2 instance using the Ubuntu package manager.

```bash
sudo apt update
sudo apt install -y webhook
```
After installing the webhook, I tested its installation by checking its version.

`webhook -version`

The installed version was 2.8.0.

Webhook is used to listen for HTTP requests and refresh script when the trigger conditions are met.

### Hook Configuration

I created a JSON configuration named [hooks.json](deployment/hooks.json) in the deployment folder using VS code. 

I creaeted this file usign the following settings:

| Setting | Purpose |
| --- | --- |
| id | Identifies the hooks as Redeploy-akuma |
| execute-command | Executes refresh.sh |
| command-working-directory | sets /home/ubuntu as the working directory |
| trigger-rule | Defines the conditions required to execute the script |
| payload-hmac-sha256 | Checks the signature of incoming request is valid |
| X-Hub-Signature-256 | Identifies the header containing the signature |

The HMAC-SHA256 trigger rule was configured to prevent unauthorized requests from executing the refresh script.

For the Repo version the secret was made as a placeholder so the key is not stored in a public location.

### Generating the Webhook Secret

I generated a random secret from my local WSL terminal using OpenSSL.

`openssl rand -hex 32`

This generates a 64-character hexadecimal secret hat will be shared between Github and webhook listener for signature verification. 

OpenSSL was chosen to generate the secret as it provides a cryptographically secure random value. I already have this located in my WSL environment and using the hexadecimal output made the secret easy to include in a JSON.

### Transferring the Configuration to EC2

After creating the configuration file in VS Code, I transferred it to EC2 instance using SCP.

`scp -i ~/vockey.pem deployment/hooks.json ubuntu@184.198.77.240:~/hooks.json`

On the EC2 isntance access to the file was restricted to 600

`chmod 600 hooks.json`

This ensures that only the file owner is able to read or modify the file.

The configuration file was modified in EC2 to replace the secret placeholder with the secret generated by OpenSSL. The actual generated secret was never included in the GitHub repository.

### Starting the Webhook Listener

I manually started the webhook listener to verify that the configuration file loaded.

`webhook -hooks hooks.json -port 9000 -verbose`

The `-hooks` option specifies the configuration file, `-port` specifies the listening port, and `-verbose` provides detailed logs to allow for troubleshooting.

The configured webhook endpoint became:

`http://184.198.77.240:9000/hooks/Redeploy-akuma`

### Valid Signature Testing

To verify that the webhook accepts authorized requests, I created a curl simulating the GitHub request.

`curl -i POST -H "Content-Type: application/json" -H "X-Hub-Signature-256: sha256=PASTED_SECRET" -d '{}' http://localhost:9000/hooks/Redeploy-akuma`

***Note the PASTED_SECRET was actually the hexadecimal secret I have stored offline. It was not included to prevent leaking the secret.***

### Workflow Trigger

The original webhook configuration would execute the refresh whenever a valid signature was received. I updated `hooks.json` to use `and` rule that requires all conditions to be met:

- The HMAC-SHA256 signature is valid.
- The GitHub event is a `workflow_run`.
- The workflow action is `completed`.
- The workflow conclusion was `success`.
- The workflow name is `Build and push Docker image`.

I chose the `workflow_run` event isntead of `push` because the event could trigger the refresh script before the GitHub Actions finished building and publishing the Docker image.

The existing CI workflow is designed to only run when a version tag is pushed. Which allowed this to work well with this design.

### Workflow Trigger Testing

I tested the updated webhook configuration by simulating a failed and a successful Github workflow.

The failed workflow was simulated using the payload:

`PAYLOAD='{"action":"completed","workflow_run":{"name":"Build and push Docker image","conclusion":"failure"}}'`

The webhook received the request but did not execute a refresh script as the trigger conditions were not met.

A successful payload was simulated:

`PAYLOAD='{"action":"completed","workflow_run":{"name":"Build and push Docker image","conclusion":"success"}}'`

For the payloads I input my secret password as a local variable:

`read -rs SECRET`

After storing my secret locally I then created a new signature for each payload test and generated a new request using the two individual payloads:

```bash
SIGNATURE=$(printf '%s' "$PAYLOAD" | openssl dgst -sha256 -hmac "$SECRET" -hex | awk '{print $NF}')

curl -i -X POST -H "Content-Type: application/json" -H "X-GitHub-Event: workflow_run" -H "X-Hub-Signature-256: sha256=$SIGNATURE" -d "$PAYLOAD" http://localhost:9000/hooks/Redeploy-akuma
```
The successful workflow triggered the refresh script. I verified the Docker container ID changed using `docker ps` confirming the container was replaced.

After successful verification it is also important to:

`unset SECRET SIGNATURE PAYLOAD`

This removes the local stored variables.

### Configuring Webhook as a Systemd Service

I created [webhook.service](deployment/webhook.service) to allow the webhook listener to run in the background automatically when the EC2 instance boots.

The service is configured with:

- After=docker.service - Starts webhook after Docker.
- Requires=docker.service - Requires Docker to be started with the webhook service.
- User=ubuntu - Runs webhook using the Ubuntu user that has access to the Docker.
- ExecStart - Starts webhooks using hook configuration on port 9000 with verbose logging.
- Restart=on-failure - Restarts the service if it fails
- WantedBy=multi-user.target - Allows the service to start automatically during system boot.

This file was transferred to EC2 from my local WSL terminal using:

`scp -i ~/vockey.pem deployment/webhook.service ubuntu@184.198.77.240:~/webhook.service`

On the EC2 instance, I copied the file to the systemd directory.

`sudo cp webhook.service /etc/systemd/system/webhook.service`

I followed this by reloading systemd and enabled the service.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now webhook.service
```

The --now flag allowed me to start the service while enabling it to start automatically at boot. 

I verified the service was running using `systemctl status webhook.service`.

### Systemd Reboot Test

To verify the webhook would start after a reboot, I restarted the EC2 instance using `sudo reboot`.

After reconnecting via SSH I checked the status of systemd and docker.

```bash
systemctl status webhook.service
docker ps
```

The webhook service was enabled and running without having to manually start it. The `Redeploy-akuma` hook was loaded and listening on port 9000.

### Troubleshooting

During testing, the webhook returned an `exec format error` when attempting to execute `refresh.sh`. 

Inspecting `refresh.sh` I found that I had included an empty line at the begining of the file before `#!/bin/bash`. I removed this empty line manually in EC2 using `vim` and in the GitHub Repo.

After this update I attempted the testing again. Using `docker ps` to show the container ID changed. It did confirming the webhook was successful in executing the refresh script.

## Part 3 - GitHub Webhook

### Security Group Configuration

To allow GitHub to communicate with the webhook listener, I needed to allow inbound TCP traffic on port 9000. Instead of this being open to all address I wanted to restrict it to GitHub's IP. I obtained GitHub's published webhook IP ranges using the GitHub Meta API. These are a simple google search for GitHub IP addresses to find.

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

I only included the IPv4 ranges since this instance uses an Elastic IPv4 IP. 

### GitHub Webhook Configuration

I configured the webhook in GitHub repository under Settings -> Webhooks.

The webhook was configured with:

| Settings | Value |
| --- | --- |
| Payload URL | http://184.198.77.240:9000/hooks/Redeploy-akuma |
| Content Type | application/json |
| Secret | Generated OpenSSL secret saved securely |
| Event | Workflow runs |
| Active | Enabled |

I selected the workflow run event instead of push events to ensure that the Docker image has been built and published before the refresh script executes. The hook definition checks the workflow completed successfully.

### GitHub Webhook Connectivity Test

The initial webhook delivery failed to connect to the EC2 instance. I found the instance had shutdown and needed a startup cycle.

I also noticed during checking that my initial URL was invalid and missing the /hooks/. 

Once I corrected the URL and restarted the EC2 instance and verified the webhook was listening, I redelivered the GitHub ping.

I checked the webhook service logs usings: `sudo journalctl -u webhook.service -n 15 --no-pager`

The webhook successfully received the ping request from GitHub at the IP address `9.234.98.173` and returned a HTTP 200 response.

Since this was just a ping it did not satisfy the trigger conditions since no workflow was completed. This confirmed GitHub communicated with the EC2 instance without unnecessary actions.

### End-to-End CD Testing

To test the entire continuous deployment process, I changed the background color I previously changed to test CI back in web-content/style.css. This provided a visible change that could be used to easily verify the updated site was deployed.

Before the deployment I took the existing Docker ID using `docker ps`.

I committed and pushed the website chagnes using:

```bash
git add web-content/style.css
git commit -m "Update website background for testing"
git push origin main
```

This was a simple test to verify the workflow and webhook were triggering with the appropriate responses. No update to the website was noted and no webhook was triggered. 

I then created and pushed a versioned tag to trigger the Action workflow.

```bash
git tag -a v1.2.0 -m "CD Version Test"
git push origin v1.2.0
```

I was able to monitor the webhook service on the EC2 instance using `sudo journalctl -u webhook.service -f`

The GitHub Actions workflow built an dpushed the updated Docker image. The webhook received many requests during this time, but it would not trigger the refresh script until all trigger conditions were met.

The webhook automatically executed `/home/ubuntu/refresh.sh`. This stopped and removed the container. It pulled the updated image from Docker Hub and restarted the new container.

After the deployment completed, I ran `docker ps` again and verified the image container ID had changed. I did a hard refresh of the website using `ctrl+F5` and verifeid the background color had changed back.

### GitHub vs. Docker Hub Webhooks

Both Github and Docker Hub have webhooks that can be used to automate deployment.

| GitHub Webhooks | Docker Hub Webhooks |
| --- | --- |
| Can trigger based on GitHub Action events. | Triggers when an image is pushed to a Docker Hub Repository. |
| Provides information about the workflow and its result | Provides information about the image repository and tag |
| Can filter for successful workflow completion | Can filter incoming payload based ont image tag. |
| Configured through GitHub Repositor settings | Configured throguh Docker Hub Repository settings. |

I chose GitHub webhooks because GitHub Actions was configure in Project 6. By checking the workflow completed successfully I can ensure the image has been published before executing the refresh script. 

GitHub also allows for a configured shared secret to verify incoming requests.

Docker Hub webhooks would be a reasonable solution to only run the refresh after a successful push like I configured through GitHub. But, when I push to Docker it publishes multiple image tags, so I feel that this would run the script an unneccessary amount of times without additional rules being added.

Using GitHub allowed me to build on the existing configuration.

GitHub Provides an HMAC-SHA256 signature that allows the receiver to verify that the payload was signed using a shared secret. Docker Hub provides image push notifications, but its documentation does not describe an equivalent signature. GitHub's documented signature verification was another reason that selecting GitHub was better for deployment.

And lastly, The project was designed around GitHub. Docker was not a viable option in my head due to this until I had to research to comapare the two sites.

## Testing and Proof

![EC2 Instance & Security Group](images/EC2InstanceSG.png) 

This screenshot shows the instance built and running, as well as, the inbound security group rules created for this instance.

![Website Running](images/InitialWebsiteConfirmation.png)

This screenshot shows the website running via the docker image at the EIP assigned to the EC2 instance.

![Docker without Sudo](images/DockerWithoutSudo.png)

This screenshot shows the docker version and docker container running without the use of Sudo

![Refresh Script](images/RefreshScript.png)

This screenshot shows the container ID changing after succesful run of the refresh script.

![Restart In Action](images/DockerRestart.png)

Screenshot showing the docker container restart policy works as intended.

![webhook loading](images/WebhookWorking.png)

Screenshot showing the webhook was able to be manually started and successfully loaded.

![Rejected Webhook](images/rejectedWebhook.png)

Screenshot of a simulated webhook request without a valid secret included. Fails testing as should.

![Valid Signature](images/ValidSignature.png)

Screenshot showing a valid signature will update the site

![GitHub Trigger Test Failure](images/gitHubRejection.png)

Shows the updated JSON refuses the refresh when the conditions are not met, in this case a failed build.

![Successful GitHub Trigger Test](images/SuccessfulGitHubTest.png)

Shows the JSON successfully builds when conditions are met.

![Webhook Secret](images/WebhookSecret.png)

This screenshot shows the secret is configured but also hidden so it is not available to the general public.

![Webhook Deliver](images/WebhookDelivery.png)

Shows the initial failed ping and the successful redelivery

![Incoming Ping](images/IncomingPing.png) 

Screenshot showning the Github ping coming in and its successful 200 response

![Pre-Version test](images/PreversionTest.png)

A test of the website with the journactl logs in real time. Did a commit without a versioning tag. Did not update the website.

![Successful v1.2.0](images/successfulversion.png)

Screenshot showing the new webhook triggered a workflow action based on the triggers being met.

![Docker V1.2.0](images/DockerVersion.png)

Screenshot showing the updated docker version after the webhook ran.

![Webhook Delivery Logs](images/WebhookDeliverylog.png)

Screenshot showing the webhook delivery success.

![PreWebhookDocker](images/PrewebhookDocker.png)

Screenshot showing the pre webhook run docker id.

![Post Webhook Docker](images/PostWebhookDocker.png)

Screenshot showing the docker id updated after the webhook ran.

![Updated website](images/webhookupdatedsite.png)

Screenshot showing the website was updated by the webhook update.

## References

- [Systemctl Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) - Provides a great overview of systemctl, this was used specifically to see the flag, --now, that combines systemctl enable and systemctl start.

- [Docker without Sudo](https://docs.docker.com/engine/install/linux-postinstall) - Adding user to the Docker group so commands can run without sudo.

- [Adnanh Webook](https://github.com/adnanh/webhook) - Webhook repository. Shows how to install and configure webhook in an ubuntu instance. 

- [Hook Definition Documentation](https://github.com/adnanh/webhook/blob/master/docs/Hook-Definition.md) - configure hook ID, executable scripts, working directory, and signature verification rules.

- [Webhook Command-line](https://github.com/adnanh/webhook/blob/master/docs/Webhook-Parameters.md) - command line options to start the listener

- [GitHub Validating Webhook Deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) - Understanding the HMAC-SHA256 signature.

- [OpenSSL - rand](https://docs.openssl.org/3.0/man1/openssl-rand/) - generating a random webhook secret.

- [GitHub Payloads and Webhook Events](https://docs.github.com/en/webhooks/webhook-events-and-payloads) - Helps understand how workflow completion, conclusions, and name parameters work.

- [Docker Hub Webhooks](https://docs.docker.com/docker-hub/repos/manage/webhooks) - Researching Docker Hub webhooks to compare against GitHub Webhooks.

- [Systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) - Service execution and restart behavior.

- [Systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) - Service dependencies and startup ordering.

- [Systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) - setting the user running the service.

- [Google](https://google.com) - A search for "GitHub IP addresses" was performed to find the appropriate IP address for the project.

- [Github Meta API](https://api.github.com/meta) - Gives the list of current GitHub IP addresses. Hooks appear towards the top of the list.

- [Creating Webhooks on GitHub](https://docs.github.com/en/webhooks/using-webhooks/creating-webhooks) - How to configure a repository webhook.

- [Github Redelivery of webhook](https://docs.github.com/en/webhooks/testing-and-troubleshooting-webhooks/redelivering-webhooks) - Redeliver a test webhook.

- [Lucid Chart](https://lucidchart.com) - Used to create the architecture diagram to represent the project.