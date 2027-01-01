# Load Balancing Docker Web Applications with NGINX on Azure Linux Virtual Machines

## Objective

Run a Docker web application container on two Ubuntu backend virtual machines in East US and route traffic to them through an NGINX reverse proxy load balancer.

## Resources Created

- Load balancer virtual machine `loadbalancer`, Standard B2s, Ubuntu 24.04 LTS, East US, public IP address `20.25.70.223`
- Backend virtual machine `webserver1`, Standard B2s, Ubuntu 24.04 LTS, public IP address `172.173.221.48`
- Backend virtual machine `webserver2`, Standard B2s, Ubuntu 24.04 LTS, public IP address `172.173.243.118`
- Virtual networks `vnet-eastus-1`, `vnet-eastus-2`, and `vnet-eastus-3`, `172.16.0.0/16`
- Docker image `webapp:latest` and container `webapp-container` on each backend, publishing port 80
- NGINX upstream backend pool and reverse proxy on `loadbalancer`

## Implementation

### 1. Inspect the virtual machines

Confirmed `loadbalancer`, `webserver1`, and `webserver2` were running in East US with their public and private IP addresses.

![Load balancer virtual machine](images/01-loadbalancer-virtual-machine.png)

![Webserver1 virtual machine](images/02-webserver1-virtual-machine.png)

![Webserver2 virtual machine](images/03-webserver2-virtual-machine.png)

### 2. Verify Docker on the backends

Ran `docker --version` on both backends and confirmed Docker version 29.9.1.

![Verify Docker on webserver1](images/04-verify-docker-webserver1.png)

![Verify Docker on webserver2](images/05-verify-docker-webserver2.png)

### 3. Create the web application files

Created a `webapp` directory on each backend with an `index.html` page and a `Dockerfile` based on `nginx:alpine`.

![Create web app on webserver1](images/06-create-web-app-webserver1.png)

![Create web app on webserver2](images/07-create-web-app-webserver2.png)

### 4. Build and run the containers

Built `webapp:latest` and started detached container `webapp-container` publishing port 80 on each backend.

![Build and run container on webserver1](images/08-build-run-container-webserver1.png)

![Build and run container on webserver2](images/09-build-run-container-webserver2.png)

### 5. Verify the running containers

Ran `docker ps` on both backends and confirmed `webapp-container` was up with port 80 published.

![Verify container on webserver1](images/10-verify-container-webserver1.png)

![Verify container on webserver2](images/11-verify-container-webserver2.png)

### 6. Install and configure NGINX on the load balancer

Installed NGINX on `loadbalancer` and configured `/etc/nginx/sites-available/default` with an upstream backend pool and `proxy_pass` to the backend servers.

![Install NGINX on load balancer](images/12-install-nginx-loadbalancer.png)

![Configure NGINX upstream](images/13-configure-nginx-upstream.png)

### 7. Test and restart NGINX

Ran `sudo nginx -t` to confirm the configuration syntax was valid, then restarted the NGINX service with `systemctl`.

![Test NGINX configuration](images/14-test-nginx-configuration.png)

![Restart NGINX](images/15-restart-nginx.png)

### 8. Review the deployed resources

Reviewed the resource group to confirm the three virtual machines, public IP addresses, network security groups, network interfaces, disks, and virtual networks in East US.

![Resource group resources](images/16-resource-group-resources.png)

![Resource group resources continued](images/17-resource-group-resources-continued.png)

## Validation

Opened `http://20.25.70.223` in a web browser and confirmed the `Welcome to Web App!` page was served through the NGINX reverse proxy load balancer.

![Validate web application](images/18-validate-web-application.png)

## Key Learnings

- Building Docker images from a Dockerfile based on `nginx:alpine`
- Running detached containers with published ports
- NGINX upstream pools and reverse proxy configuration
- Testing NGINX configuration before restarting the service
- Load balancing web traffic across backend virtual machines
