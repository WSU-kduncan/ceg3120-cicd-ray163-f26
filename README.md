# CEG3120 - Continuous Integration and Deployment

This repository contains the work for CEG3120 Projects 6 and 7. 


## Repository Contents

- [README-CI.md](README-CI.md) - Project 6 documentation covering Docker image creation, GitHub Actions, DockerHub, and semantic versioning for updates.
- [README-CD.md](README-CD.md) - Project 7 documentation covering automated Docker container deployment to AWS EC2 using GitHub webhooks, scripting, and systemd.
- [web-content](web-content/) - HTML and CSS files for the Akuma Fitness website.
- [Dockerfile](Dockerfile) - Build an apache web server image using my Akuma Fitness website.
- [.github/workflows](.github/workflows/) - GitHub Actions workflow used to build and publish Docker images.
- [deployment](deployment/) - Contains the container refresh script, webhook file, and the systemd file used for continuous deployment.


## Project Summary

### Project 6 - Continuous Integration

Project 6 focused on building and publishing Docker images using GitHub Actions. The workflow was updated to allow semantic versioning so that images are published when version tags are pushed. 

[Project 6 - Continuous Integration](README-CI.md)

### Project 7 - Continuous Deployment

Project 7 builds on continuous integration pipeline by automatically deploying updated Docker images to an AWS EC2 instance. This is achieved using GitHub webhooks, a refresh script, and a systemd service that automate the deployment process.

[Project 7 - Continuous Deployment](README-CD.md)