# Zero Trust SOC Lab

Waqar Ahmad · December 2026


## Abstract

Perimeter defences treat traffic inside a trusted network as trustworthy, an assumption that Zero Trust Architecture (ZTA) replaces with per-request, identity-based access decisions (NIST SP 800-207). This report documents the incremental construction of a reproducible, single-host ZTA laboratory. Keycloak provides identity and multi-factor authentication, Pomerium is the identity-aware policy enforcement point, Gitea is the protected application, and Splunk Enterprise provides security monitoring.

Seven phases are complete: host and network preparation; container networking, storage and project structure; an identity provider with two MFA-enrolled test users, a confidential OpenID Connect client and a group claim; a protected application on a separate network; and an identity-aware proxy that authenticates users through Keycloak over locally trusted TLS; and group-based enforcement, in which an authenticated user outside the approved group receives HTTP 403 and the application's direct host port is removed. The design keeps the identity provider and the application on isolated Docker networks that only the policy enforcement point bridges.

Log forwarding to Splunk is verified for Ubuntu, Keycloak and Pomerium events, but detection engineering is not yet implemented, so the report claims only the configuration state that was verified. The remaining work will test fail-closed behaviour, session revocation and SOC detection rules against the test matrix given in the evaluation plan. Group-based access control itself is already enforced and evidenced in Phase 6.

Keywords: Zero Trust Architecture, identity-aware proxy, OpenID Connect, multi-factor authentication, Keycloak, Pomerium, Gitea, Splunk, SOC monitoring, Docker


## Introduction and objectives

This project builds a small enterprise-style Zero Trust lab that shows how identity-based access control, application protection and SOC monitoring work together. The work is organised in phases: Phase 1 prepared the infrastructure, Phase 2 built the Docker foundation, Phase 3 established the Keycloak identity foundation, Phase 4 deployed the Gitea application, Phase 5 deployed Pomerium as the authenticating proxy, Phase 6 enforced group-based access, and Phase 7 connected the logs to Splunk.

Components

- Keycloak: identity management and authentication.

- Pomerium: identity-aware proxy that enforces access.

- Gitea: the protected internal application.

- Splunk Enterprise: security monitoring and investigation (on the Windows host).

- Ubuntu Server and Docker: hosting for the application services.

Progress by phase


## Experimental environment

The lab runs on an 8 GB Windows 10 laptop with an Ubuntu Server 24.04 VM in VirtualBox, so host memory is the main constraint to watch.

Project files live in ~/zero-trust-lab/, with one folder per service. By the end of Phase 7, three containers are deployed — Keycloak, Gitea and Pomerium — with Splunk Enterprise running on the Windows host.

```
zero-trust-lab/
|-- keycloak/
|-- pomerium/
|-- gitea/
```


### Software versions and reproducibility

All services run from pinned container image tags so the lab can be rebuilt deterministically. Secrets are supplied through local .env files that are excluded from version control; only placeholder .env.example files should be published. The verified stack is: Ubuntu Server 24.04 LTS (VirtualBox VM, 4 GB RAM, 2 vCPUs) on a Windows 10 host; Keycloak 26.8.2 (quay.io/keycloak/keycloak:26.8.2); Gitea 28.4.0 (docker.gitea.com/gitea:28.4.0); Pomerium v0.34.1 (pomerium/pomerium:v0.34.1); Splunk Universal Forwarder 10.6.1.1 forwarding to Splunk Enterprise on the Windows host, index zt_lab. Every phase in this report is evidenced by screenshots and transcribed terminal output, and claims are limited to the configuration state that was actually verified; planned tests are labelled as planned and are not reported as results.

How to read this report: phases are written in build order, so statements such as “not yet enforced” describe the state at that phase, not the final state. The final verified state is summarised in the Abstract and in “State of the system after Phase 7”.


## Phase 1: Infrastructure and network configuration

Phase 1 produced a working Ubuntu VM with SSH, Docker and a private network to Windows, with zero packet loss in both directions. Splunk forwarding from Ubuntu is not configured or tested yet.


### 1. SSH access

OpenSSH Server was installed and enabled so the Windows host can reach the VM.

```
sudo systemctl enable --now ssh
```

VirtualBox Adapter 1 (NAT) has a port-forwarding rule named SSH: TCP, host 127.0.0.1:2222 to guest port 22. From Windows PowerShell:

```
ssh waqar@127.0.0.1 -p 2222
```

Result: successful.


### 2. Docker installation

Docker Engine was installed directly in the Ubuntu VM, not as Docker Desktop on Windows. Installed components: Docker Engine, Docker CLI, containerd, Buildx plugin and Compose plugin.

The waqar user was added to the docker group, and the change was applied with newgrp docker:

```
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world
```

The hello-world container downloaded and ran successfully. Resource checks (free -h, nproc, df -h /, docker ps) matched the VM specs above, and no application containers were running.


### 3. Two-adapter network design

The VM has two adapters so it can reach the internet and also talk privately to Windows.

The Windows side of the host-only network is the adapter Ethernet 2 at 192.168.56.1 (mask 255.255.255.0, network 192.168.56.0/24), with DHCP enabled in VirtualBox.


### 4. Netplan configuration

Ubuntu detected enp0s8 but did not manage it, because /etc/netplan/50-cloud-init.yaml listed only the NAT interface. A backup was saved as 50-cloud-init.yaml.backup, then the file was updated:

```
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: true
```

Validation with sudo netplan generate succeeded and the configuration was applied. ip -br addr then showed lo 127.0.0.1/8, enp0s3 10.0.2.15/24, enp0s8 192.168.56.105/24 and docker0 172.17.0.1/16.


### 5. Connectivity tests


### 6. Splunk receiving port check

Splunk Enterprise was already installed on Windows. This PowerShell command confirmed that a process listens on TCP 9997:

```
Get-NetTCPConnection -LocalPort 9997 -State Listen -ErrorAction SilentlyContinue
```

The result showed LocalAddress 0.0.0.0, LocalPort 9997, State Listen. This proves only that the port is listening. Ubuntu-to-Splunk forwarding and log ingestion will be tested in the Splunk integration phase.


### Phase 1 task checklist

- ☒ Install Ubuntu Server 24.04 LTS in VirtualBox (4 GB RAM, 2 vCPUs)

- ☒ Expand the root logical volume to 23 GB and verify storage and memory

- ☒ Install and enable OpenSSH, configure NAT port forwarding, connect over SSH

- ☒ Resolve the initial Ubuntu DNS problem

- ☒ Install Docker Engine and Compose, enable the service, configure group access, run hello-world

- ☒ Create the project directory structure

- ☒ Enable the host-only adapter and configure enp0s8 with Netplan

- ☒ Verify two-way connectivity with zero packet loss

- ☒ Verify Splunk TCP 9997 is listening


## Phase 2: Container networking, storage and project foundation

Phase 2 created two isolated Docker networks, two persistent volumes, the full project folder layout, a validated Compose foundation and a .gitignore. No application containers were deployed.


### 1. Default Docker networks

docker network ls first showed Docker's three default networks:


### 2. Custom networks

Two dedicated bridge networks separate identity services from protected applications. Their address ranges do not overlap, IPv6 is disabled, and no containers were attached in Phase 2.

```
docker network create zt-identity-net
docker network create zt-app-net
docker network ls
docker network inspect zt-identity-net
docker network inspect zt-app-net
```

Evidence: screenshot 01-docker-networks.png (docker network ls showing the 3 defaults plus both custom networks).

Terminal output (transcribed from the screenshot):

```
NETWORK ID     NAME              DRIVER    SCOPE
f00267278230   bridge            bridge    local
c4ad57aeb6ad   host              host      local
f31ec5238af2   none              null      local
c1cdd6089806   zt-app-net        bridge    local
ee4df03976a8   zt-identity-net   bridge    local
```

Concepts learned

- A user-defined bridge network gives containers automatic name resolution through Docker's embedded DNS.

- Containers on separate networks do not automatically have connectivity to each other.

- One container can join several networks. Pomerium will join both lab networks, so it can reach Keycloak and Gitea without those two sharing a network.

- Network separation alone is not Zero Trust. Docker networking sets the connectivity boundaries, and Pomerium will enforce the identity-based access policy.


### 3. Persistent volumes

Two named volumes keep application data outside the container's writable layer, so data survives when a container is removed and recreated. Both are empty until the applications are deployed.

```
docker volume create zt_keycloak_data
docker volume create zt_gitea_data
docker volume ls
docker volume inspect zt_keycloak_data zt_gitea_data
```

Evidence: screenshot 02-docker-volumes.png (docker volume ls).

Terminal output (transcribed from the screenshot):

```
DRIVER    VOLUME NAME
local     zt_gitea_data
local     zt_keycloak_data
```


### 4. Project directory structure

The project in /home/waqar/zero-trust-lab now has a folder for every later phase, so configs, Splunk content, tests and evidence each have a home.

```
zero-trust-lab/
|-- architecture/        diagrams and network design
|-- documentation/       technical docs and phase progress records
|-- keycloak/            Keycloak configuration
|-- pomerium/            Pomerium configuration and access policies
|-- gitea/               Gitea configuration
|-- splunk/
|   |-- searches/        investigation searches
|   |-- detection-rules/ SOC detection rules
|   |-- dashboards/      monitoring dashboards
|-- test-cases/          access-control and security test scenarios
|-- screenshots/
|   |-- phase-1/
|   |-- phase-2/          evidence collected during development
|-- compose.yaml
|-- .gitignore
```

```
mkdir -p architecture keycloak pomerium gitea \
  splunk/searches splunk/detection-rules splunk/dashboards \
  test-cases screenshots/phase-1 screenshots/phase-2 documentation
find . -maxdepth 3 -type d -print | sort
```

Evidence: screenshot 03-project-directories.png (the find output).

Terminal output (transcribed from the screenshot):

```
.
./architecture
./documentation
./gitea
./keycloak
./pomerium
./screenshots
./screenshots/phase-1
./screenshots/phase-2
./splunk
./splunk/dashboards
./splunk/detection-rules
./splunk/searches
./test-cases
```


### 5. Docker Engine and Compose verification

docker info, docker compose version and docker ps -a confirmed a healthy engine with nothing running.

Evidence: screenshot 04-docker-verification.png (docker compose version, docker ps -a, docker info).

Terminal output (transcribed from the screenshot):

```
$ docker compose version
Docker Compose version v5.7.2

$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED       STATUS                   PORTS   NAMES
c8b5a3e40015   hello-world   "/hello"   7 hours ago   Exited (0) 7 hours ago           angry_lehmann
200d3ed480de   hello-world   "/hello"   7 hours ago   Exited (0) 7 hours ago           dazzling_euler

$ docker info (formatted)
Server Version: 29.10.0
Storage Driver: overlayfs
Logging Driver: json-file
Cgroup Driver: systemd
Docker Root Dir: /var/lib/docker
Operating System: Ubuntu 24.04.5 LTS
CPUs: 2
Memory: 4106158080 bytes
Containers: 2 (running: 0, stopped: 2)
```


### 6. Docker Compose foundation

compose.yaml declares the existing networks and volumes as external resources, so Compose uses them instead of creating new ones. The services list is empty for now.

```
services: {}

networks:
  zt-identity-net:
    external: true
    name: zt-identity-net
  zt-app-net:
    external: true
    name: zt-app-net

volumes:
  zt_keycloak_data:
    external: true
    name: zt_keycloak_data
  zt_gitea_data:
    external: true
    name: zt_gitea_data
```

docker compose config parsed the file without a YAML error and printed name: zero-trust-lab and services: {}. Service attachments to the networks and volumes will be added when the services are defined.

Evidence: screenshot 05-phase-2-final-state.png (docker network ls, docker volume ls, docker compose config, ls -la).

Terminal output (transcribed from the screenshot; docker network ls is the same as in screenshot 01):

```
$ docker volume ls
DRIVER    VOLUME NAME
local     zt_gitea_data
local     zt_keycloak_data

$ docker compose config
name: zero-trust-lab
services: {}

$ ls -la
total 48
drwxrwxr-x 10 waqar docker 4096 Nov 17 18:09 .
drwxr-x---  6 waqar waqar  4096 Nov 17 18:07 ..
drwxrwxr-x  2 waqar waqar  4096 Nov 17 17:53 architecture
-rw-rw-r--  1 waqar waqar   280 Nov 17 18:08 compose.yaml
drwxrwxr-x  2 waqar waqar  4096 Nov 17 17:53 documentation
drwxrwxr-x  2 waqar docker 4096 Nov 17 11:28 gitea
-rw-rw-r--  1 waqar waqar   165 Nov 17 18:09 .gitignore
drwxrwxr-x  2 waqar docker 4096 Nov 17 11:28 keycloak
drwxrwxr-x  2 waqar docker 4096 Nov 17 11:28 pomerium
drwxrwxr-x  4 waqar waqar  4096 Nov 17 17:53 screenshots
drwxrwxr-x  5 waqar waqar  4096 Nov 17 17:53 splunk
```

The screenshot cuts off after splunk, so test-cases is not shown in this listing.


### 7. Git security: .gitignore

The .gitignore keeps credentials and temporary files out of GitHub:

```
# Environment files and credentials
.env
.env.*
!.env.example

# Private keys and certificates
*.key
*.pem

# Secret storage
secrets/

# Temporary files
*.tmp
*.log
```

Never publish passwords, Keycloak client secrets, OAuth client credentials, tokens, private signing keys or private certificates. .env.example may hold placeholder values only. Review the repository before publishing it.


### 8. Planned Zero Trust design

Pomerium will connect to both lab networks, so Keycloak and Gitea never need to share one.

planned Zero Trust design · 2 networks, 3 services

Planned access flow:

- The employee opens the protected Gitea URL.

- The browser connects to Pomerium.

- Pomerium redirects the user to Keycloak to authenticate.

- Keycloak verifies the user's identity.

- Pomerium evaluates the configured access policy.

- If access is authorized, Pomerium proxies the request to Gitea.

- If access is denied, Gitea stays inaccessible through the proxy.

This is the plan only. End-to-end authentication and authorization are not implemented yet.


### Evidence checklist

Save these screenshots in screenshots/phase-2/. Do not capture passwords, tokens, private keys or client secrets.


### Phase 2 task checklist

- ☒ Inspect Docker's default networks

- ☒ Create and inspect zt-identity-net and zt-app-net

- ☒ Create and inspect zt_keycloak_data and zt_gitea_data

- ☒ Prepare the project directory structure

- ☒ Verify Docker Engine and Docker Compose

- ☒ Create compose.yaml and validate it with docker compose config

- ☒ Create .gitignore

- ☒ Perform final infrastructure verification


## Phase 3: Identity provider, MFA and OIDC client

Phase 3 deployed Keycloak 26.8.2 with Docker Compose and built the identity foundation: a dedicated realm, two MFA-protected employees, a gitea-users group, a confidential OIDC client for Pomerium, and a group claim mapper. Pomerium and Gitea are not deployed yet, and no access policy is enforced.


### 1. Pre-deployment checks

Before deploying, the Ubuntu server was verified.


### 2. Keycloak deployment

Keycloak is an open-source identity and access management platform. In this lab it is the Identity Provider (IdP): it manages employee identities and authenticates users, and Pomerium will use that identity information for access decisions.

- Image: the version is pinned to quay.io/keycloak/keycloak:26.8.2, which is more predictable than latest.

- Admin password: generated with openssl rand -hex 24 and kept private. An earlier password was exposed during troubleshooting and was replaced.

- Environment file: .env in /home/waqar/zero-trust-lab/ holds KC_BOOTSTRAP_ADMIN_USERNAME=ztadmin and KC_BOOTSTRAP_ADMIN_PASSWORD (value private). It is protected with chmod 600 .env, shows as -rw------- under ls -l .env, and is excluded by .gitignore.

Keycloak was added as the first real service in compose.yaml:

```
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.8.2
    command: ["start-dev"]
    env_file:
      - .env
    environment:
      KC_HOSTNAME: "http://keycloak.zt.test:8080"
    ports:
      - "192.168.56.105:8080:8080"
    volumes:
      - zt_keycloak_data:/opt/keycloak/data
    mem_limit: 1g
    restart: unless-stopped
    networks:
      zt-identity-net:
        aliases:
          - keycloak.zt.test
```

(The networks and volumes sections from Phase 2 remain unchanged below it.)

```
docker compose config --quiet
docker compose pull keycloak
docker compose up -d keycloak
docker compose ps
docker compose logs --tail=80 keycloak
```

The config validated cleanly, the image downloaded, and the container zero-trust-lab-keycloak-1 came up publishing 192.168.56.105:8080 -> 8080/tcp. The logs showed a deprecation warning about previously enabled features, which was not a startup failure.

Evidence: Keycloak container running.


### 3. Administration console and realm

The console opened from Windows at http://192.168.56.105:8080, signed in as ztadmin. The admin account is separate from the ordinary employee accounts, which supports least-privilege administration.

A realm is an isolated identity environment with its own users, groups, roles, clients and authentication settings. The master realm is kept for administration, and a new realm named zero-trust-lab was created through Manage realms, then Create realm.


### 4. Employee accounts

Two employees were created to demonstrate the difference between authentication (who you are) and authorization (what you may access). Each has a separate private password with Temporary set to OFF.

Both accounts were verified by signing in to the Keycloak Account Console.


### 5. Multi-factor authentication (TOTP)

MFA combines something you know (the password) with something you have (an authenticator app generating time-based one-time codes).

Employee1 MFA steps: log in, open Account Security, then Signing in, then Authenticator Application setup, scan the QR code, enter the generated code, sign out, and start a fresh login to confirm Keycloak asks for the code. Employee2 completed the same process with a separate authenticator credential. Both signed in successfully with password plus OTP.

Never share QR codes, OTP seeds, recovery codes or live verification codes, and keep them out of screenshots.


### 6. The gitea-users group

Groups let access be defined by membership instead of per user. In the zero-trust-lab realm, the group gitea-users was created (Groups, then Create group).

Employee2 is the authenticated but unauthorized test user. Group membership alone does not block anything: Pomerium must receive the group claim and enforce the policy later.


### 7. Local hostnames

To get consistent URLs, three names were added to the Windows hosts file (C:\Windows\System32\drivers\etc\hosts, edited in Notepad as administrator, with no # comment character):

```
192.168.56.105 authenticate.zt.test
192.168.56.105 gitea.zt.test
192.168.56.105 keycloak.zt.test
```

The DNS cache was cleared with ipconfig /flushdns, and ping -n 1 on each hostname resolved to 192.168.56.105 with successful replies. Keycloak's canonical address is now http://keycloak.zt.test:8080, matching the Docker network alias.


### 8. OIDC client for Pomerium

OpenID Connect (OIDC) is an identity layer on OAuth 2.0 that lets an application authenticate users through an external provider. Here Keycloak is the Identity Provider, Pomerium is the OIDC client (relying party), and Gitea is the protected application.

The client was created in the zero-trust-lab realm (Clients, then Create client): type OpenID Connect, Client ID pomerium.

Keycloak generated a client secret for the confidential client. It must be stored privately, supplied to Pomerium through secure configuration later, and never published. Pomerium itself is not deployed yet.


### 9. Group Membership protocol mapper

Keycloak stores group membership, but Pomerium needs it inside the OIDC token or UserInfo response. A protocol mapper controls what goes into those responses. A Group Membership mapper was added to the pomerium-dedicated client scope:

The intended claim for employee1 is "groups": ["/gitea-users"], and for employee2 it is an empty list. These are illustrative examples, not exported tokens.


### 10. OIDC discovery document

The discovery document is JSON that tells OIDC clients where Keycloak's endpoints are. It was opened at:

```
http://keycloak.zt.test:8080/realms/zero-trust-lab/.well-known/openid-configuration
```

The fields issuer, authorization_endpoint, token_endpoint and jwks_uri were checked. The issuer is http://keycloak.zt.test:8080/realms/zero-trust-lab, and the endpoints use the configured hostname, so Keycloak publishes its metadata under the expected canonical name.


### 11. Group claim validation

The client evaluation feature (Clients, then pomerium, then Client scopes, then Evaluate) was used to confirm the claims for each employee without exporting full tokens.

- Employee1 shows the /gitea-users group in the evaluated identity information.

- Employee2 shows no /gitea-users membership.

The planned policy is: if groups contains /gitea-users, allow Gitea; otherwise deny. It is not enforced yet and will be implemented in Pomerium.


### Phase 3 security considerations

- Admin credentials live in a private .env file protected by Linux permissions.

- Passwords, OTP seeds and the client secret stay out of documentation and GitHub.

- Employee1 and employee2 have separate passwords and separate MFA credentials.

- The Pomerium client is confidential, and Gitea will sit behind Pomerium.

- Keycloak runs in development mode over HTTP, so it is limited to this isolated lab. Production would need HTTPS, a proper database, backups and a security review before any internet exposure.


### Phase 3 task checklist

- ☒ Check Ubuntu resources, pull the Keycloak image and create the protected .env

- ☒ Add Keycloak to Compose with network, volume, memory limit and restart policy

- ☒ Start Keycloak and verify the administration console

- ☒ Create the zero-trust-lab realm

- ☒ Create employee1 and employee2

- ☒ Configure and test MFA for both employees

- ☒ Create gitea-users; add employee1 and leave employee2 outside

- ☒ Register the confidential Pomerium OIDC client with callback URL and web origins

- ☒ Create the Group Membership mapper

- ☒ Configure Windows hostnames, the Keycloak hostname and the Docker alias

- ☒ Verify the OIDC discovery document

- ☒ Evaluate group claims for both employees


## Phase 4: Deployment of the protected application (Gitea)

Phase 4 deployed Gitea 28.4.0 as the protected resource of the lab. It runs beside Keycloak on its own network, with SQLite storage, a persistent volume and a private test repository. Access to it is not yet mediated by Pomerium, so the host port published for installation is a deliberate, temporary exposure.


### 1. Role of the application in the experimental design

Gitea is a self-hosted Git service. In this study it is the resource that the Zero Trust control plane must protect, so it gives the access-control experiments a realistic target rather than a placeholder web page. The two test identities created in Phase 3 define the expected outcomes.

The expected outcomes are hypotheses for later phases. No access decision is enforced until Pomerium is deployed and configured.


### 2. Pre-deployment resource assessment

The VM has 4 GB of RAM and Keycloak was already running, so resources were measured before adding a second service.

The margin was adequate for a lightweight second service. That finding drove the database decision below.


### 3. Design decisions


### 4. Compose configuration

Gitea was added to compose.yaml and the existing Keycloak service was preserved:

```
  gitea:
    image: docker.gitea.com/gitea:28.4.0
    environment:
      USER_UID: "1000"
      USER_GID: "1000"
      GITEA__database__DB_TYPE: "sqlite3"
      GITEA__server__DOMAIN: "gitea.zt.test"
      GITEA__server__ROOT_URL: "http://gitea.zt.test:3000/"
      GITEA__server__HTTP_PORT: "3000"
    ports:
      - "192.168.56.105:3000:3000"
    volumes:
      - zt_gitea_data:/data
    mem_limit: 512m
    restart: unless-stopped
    networks:
      zt-app-net:
        aliases:
          - gitea.zt.test
```


### 5. Deployment and verification

```
docker compose config --quiet
docker compose config --services
docker compose pull gitea
docker compose up -d gitea
docker compose ps
docker compose logs --tail=80 gitea
```

Validation passed, and --services listed both gitea and keycloak, which confirmed that adding Gitea did not displace Keycloak. Both containers were then running. The Keycloak container was untouched by the deployment.

Figure A shows the evidence. docker compose ps lists both containers, and the Gitea log reports version 28.4.0 in RunMode: prod, with the configuration at /data/gitea/conf/app.ini, the web server listening on port 3000, and the application URL http://gitea.zt.test:3000/.

One observation from the log is worth recording. Gitea's built-in SSH server started and listened on port 22 inside the container, although the installer's SSH port was left empty and the Compose file publishes only port 3000. In the docker compose ps output the SSH port appears as an unpublished container port, so it is not reachable from the host. A Zero Trust design should not leave unused services running, so disabling the built-in SSH server is recorded as a hardening task.


### 6. Initial installation

The installer was reached from Windows at http://gitea.zt.test:3000/, which resolved through the hosts file entry made in Phase 3.

The settings were chosen to keep the application closed by default: nobody can self-register and nothing is visible without signing in. After the install, Gitea redirected to its dashboard as giteaadmin. This administrator is separate from the Keycloak administrator ztadmin, so each system has its own privileged account. At this stage Gitea still authenticates users locally, and Keycloak single sign-on is not yet connected.


### 7. Test repository

A private repository was created as a target for later access tests.


### 8. Persistent storage verification

```
docker inspect zero-trust-lab-gitea-1 --format '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{println}}{{end}}'
```

The output was zt_gitea_data -> /data, which confirms that the application data, including the SQLite database and repositories, sits on the named volume from Phase 2 and not in the container's writable layer. A volume protects data across container recreation but is not a backup.


### 9. State of the system after Phase 4

Keycloak and Gitea still share no network, and neither is integrated with the other. The target request path is: employee browser, Pomerium, Keycloak for identity verification, the Pomerium access policy, then Gitea.


### 10. Security considerations

- Gitea sits on a dedicated Docker network, with its data on a named volume.

- Self-registration is off and sign-in is required to view pages.

- The Gitea and Keycloak administrators have separate credentials.

- SMTP is unconfigured, which suits an isolated lab.

- The direct port 3000 exposure is temporary. Pomerium is meant to become the only entry point, and the published port should then be removed.

- Gitea logs are not yet collected by Splunk.

- Before any external exposure: enable HTTPS, review administrator security and registration policy, configure backups, review reverse-proxy headers, restrict network exposure and review Gitea's security settings.


### Phase 4 task checklist

- ☒ Assess memory, disk and Keycloak load before deployment

- ☒ Select SQLite and a pinned Gitea image

- ☒ Add Gitea to Compose on zt-app-net with a volume, memory cap and restart policy

- ☒ Validate the Compose file, pull the image and start Gitea

- ☒ Verify both containers and the Gitea startup log

- ☒ Complete the installer with registration disabled and sign-in required

- ☒ Create the giteaadmin account

- ☒ Create the private zt-lab-demo repository

- ☒ Verify the zt_gitea_data mount at /data


## Phase 5: Policy enforcement point and OIDC integration (Pomerium)

Phase 5 (23 November 2026, dated from the file timestamps) deployed Pomerium v0.34.1 as the identity-aware proxy. It runs over locally trusted TLS, joins both Docker networks, and delegates authentication to Keycloak through OpenID Connect. Both test employees authenticated with password and OTP and were proxied to Gitea. The active policy is deliberately permissive, so this phase establishes authentication only. Group-based authorization is not yet enforced, and employee2 is therefore not yet denied.


### 1. Role of the policy enforcement point

Pomerium is an identity-aware proxy: unlike a plain reverse proxy, it makes an access decision per request from the identity it receives. Authentication and authorization are separate decisions, and each belongs to a different component.

The network design supports this split. Pomerium joins zt-identity-net to reach Keycloak and zt-app-net to reach Gitea, so those two services never need a shared network. The network layout alone does not enforce Zero Trust, since the decisions come from Pomerium's policy.


### 2. Pre-deployment assessment


### 3. Transport security with a local certificate authority

Pomerium serves HTTPS, so browsers must trust the certificate it presents. In an isolated lab no public authority will issue certificates for *.zt.test names, so a local development authority was created with mkcert.

3.1 Installation. The prerequisites ca-certificates, curl and libnss3-tools were installed, then mkcert (version 1.4.4). The first package installation failed because Ubuntu could not resolve DNS. Resolution was restored on the NAT interface, after which apt update and the installation succeeded.

3.2 Certificate authority. mkcert -install created a new local CA and added it to Ubuntu's trust store. mkcert -CAROOT reported /home/waqar/.local/share/mkcert, which holds two files:

Whoever holds the CA key can mint a certificate for any hostname that the trusting machine will accept, so this key is the most sensitive file in the transport layer.

3.3 Server certificate. One certificate covering both browser-facing hostnames was issued:

```
mkdir -p ~/zero-trust-lab/pomerium/certs
mkcert -cert-file ~/zero-trust-lab/pomerium/certs/pomerium.pem \
       -key-file  ~/zero-trust-lab/pomerium/certs/pomerium-key.pem \
       authenticate.zt.test gitea.zt.test
chmod 600 ~/zero-trust-lab/pomerium/certs/pomerium-key.pem
chmod 644 ~/zero-trust-lab/pomerium/certs/pomerium.pem
```

The certificate expires on 23 February 2029. It was checked with openssl x509 -in .../pomerium.pem -noout -subject -ext subjectAltName, which listed DNS:authenticate.zt.test, DNS:gitea.zt.test, and the key was checked with openssl pkey -in .../pomerium-key.pem -check -noout, which returned Key is valid. The listing shows the private key at mode -rw------- and the certificate at -rw-r--r--.

3.4 Trust on Windows. Chrome on Windows must also trust the CA. Only the public certificate was copied, over the existing SSH port forward, and installed for the current user:

```
scp -P 2222 waqar@127.0.0.1:/home/waqar/.local/share/mkcert/rootCA.pem "$env:USERPROFILE\Downloads\zt-lab-rootCA.pem"
certutil -user -addstore -f Root "$env:USERPROFILE\Downloads\zt-lab-rootCA.pem"
```

The store query returned the subject CN=mkcert waqar@ubuntulab, OU=waqar@ubuntulab, O=mkcert development CA, thumbprint 255D8981D9CC16E2682B8FA4CE392C3020454E3E and expiry 23 November 2036. A thumbprint is a public fingerprint and is safe to publish. The trust is limited to this Windows user and should be removed when the lab is retired.


### 4. Secrets and credential management

Pomerium needs several independent secrets. Their values are never recorded in this report.

The signing key is separate from the TLS key. pomerium/.env and pomerium/signing-key.pem were both set to mode 600 with chmod, and stat -c '%a %n' confirmed 600 for each. The signing key passed openssl pkey -check. The .env file is covered by .gitignore. Because *.pem is also ignored, the certificates, CA files and signing key will not appear in the repository, so a reader reproducing the lab must regenerate them with mkcert and OpenSSL.


### 5. Pomerium configuration

The file pomerium/config.yaml defines the identity provider, the authentication service, TLS, the signing key and one protected route:

```
authenticate_service_url: https://authenticate.zt.test
idp_provider: oidc
idp_client_id: pomerium
idp_provider_url: http://keycloak.zt.test:8080/realms/zero-trust-lab
address: ":443"
certificate_file: /pomerium/certs/pomerium.pem
certificate_key_file: /pomerium/certs/pomerium-key.pem
signing_key_file: /pomerium/signing-key.pem
cookie_domain: zt.test
routes:
  - from: https://gitea.zt.test
    to: http://gitea:3000
    allow_any_authenticated_user: true
    pass_identity_headers: true
```

The last policy line is the key caveat of this phase. It requires authentication but not membership of any group, so it was used to verify the integration and is not the intended Zero Trust policy. Its replacement by a gitea-users rule is the first task of Phase 6. Gitea has its own local accounts and is not configured to trust the forwarded identity headers, so Gitea itself does not yet know which employee Pomerium authenticated.


### 6. Compose integration and deployment

Pomerium was added as the third service, pinned to pomerium/pomerium:v0.34.1:

```
  pomerium:
    image: pomerium/pomerium:v0.34.1
    env_file:
      - ./pomerium/.env
    ports:
      - "192.168.56.105:443:443"
    volumes:
      - ./pomerium/config.yaml:/pomerium/config.yaml:ro
      - ./pomerium/certs:/pomerium/certs:ro
      - ./pomerium/signing-key.pem:/pomerium/signing-key.pem:ro
    mem_limit: 512m
    restart: unless-stopped
    networks:
      - zt-identity-net
      - zt-app-net
```

```
docker compose config --quiet
docker compose config --services
docker compose pull pomerium
docker compose up -d pomerium
docker compose ps
```

Validation passed and --services listed pomerium, gitea and keycloak, so the earlier services were preserved. The image was downloaded (image ID 386ba3b0b83b, reported size about 914 MB). Deployment left the Keycloak and Gitea containers and volumes untouched. docker compose ps shows Pomerium running and publishing 192.168.56.105:443->443/tcp.

Figure I: docker compose ps with Keycloak, Gitea and Pomerium running


### 7. Resource impact

Memory was sampled again after deployment with docker stats --no-stream.

Together the three containers used about 835 MiB, within the VM's 3.8 GiB. These are single samples taken at one moment and are not resource requirements.


### 8. OIDC integration

OpenID Connect lets Pomerium (the relying party) rely on Keycloak (the identity provider) to authenticate users. The Keycloak side was prepared in Phase 3: a confidential client pomerium using the standard flow only (direct access grants, implicit flow and service-account roles are off), the redirect URI https://authenticate.zt.test/oauth2/callback, the web origin https://authenticate.zt.test, and a Group Membership mapper that places the groups claim in the ID token, access token and UserInfo response. The discovery document at http://keycloak.zt.test:8080/realms/zero-trust-lab/.well-known/openid-configuration reports the issuer http://keycloak.zt.test:8080/realms/zero-trust-lab, with endpoints under the same hostname.

The issuer is plain HTTP in this lab, while everything the browser sees from Pomerium is HTTPS. Production would require HTTPS on the identity provider as well.


### 9. End-to-end authentication tests

Each test used a fresh Chrome Incognito window and the Windows hosts entries for authenticate.zt.test, gitea.zt.test and keycloak.zt.test from Phase 3.

Both employees passed through, which is the expected outcome of the temporary policy. It confirms that the OIDC integration and the authenticated proxy path work. It does not show group-based authorization, since the policy never examines the groups claim.

Figure J: the Keycloak sign-in page for the zero-trust-lab realm

Figure K: the Gitea page served through the Pomerium hostname

Evidence limits. Figures J and K are cropped and do not show the browser address bar, so they do not show the HTTPS hostname, the certificate padlock or which user was signed in. Figure K is Gitea's landing page, not a signed-in dashboard. There is no screenshot of the employee2 test. The results above therefore rest on the written test record, and the evidence should be strengthened by recapturing both tests with the address bar and the user visible.


### 10. State of the system after Phase 5

The verified request path is: employee browser, Pomerium HTTPS gateway, Keycloak OIDC login with password and MFA, a Pomerium authenticated session, then the internal Gitea service. The direct route to Gitea on port 3000 still exists, so Pomerium is not yet the only entry point.


### 11. Security considerations

- The CA private key stayed on Ubuntu, and only the public CA certificate went to Windows.

- The TLS key, the Pomerium .env and the signing key all have restricted permissions and are git-ignored.

- Configuration, certificates and the signing key are mounted read-only into the container.

- Both employees used separate MFA credentials, and the Keycloak and Gitea volumes were preserved.

- Open items: group-based authorization is not enforced, Gitea port 3000 is still directly reachable, the identity provider still uses HTTP, the lab CA is trusted on one Windows user, Splunk log collection is pending, and there is no backup and recovery procedure.


### Phase 5 task checklist

- ☒ Assess resources, check the Keycloak and Gitea state and confirm port 443 is free

- ☒ Install mkcert 1.4.4 and its prerequisites

- ☒ Create the local CA and verify its files and permissions

- ☒ Issue and verify the Pomerium certificate for both hostnames

- ☒ Install the public CA certificate in the Windows user trust store

- ☒ Generate and protect the Pomerium secrets and signing key

- ☒ Write pomerium/config.yaml with the Keycloak OIDC provider and the Gitea route

- ☒ Add Pomerium to Compose on both networks, validate, pull and deploy

- ☒ Verify the three containers and their resource use

- ☒ Test employee1 and employee2 authentication through Pomerium


## Phase 6: Group-based access enforcement

Phase 6 (reported 24 November 2026) turned the proxy from an authenticator into a policy enforcement point. The temporary rule that admitted every authenticated user was replaced by a rule that also requires membership of the Keycloak group /gitea-users, and Gitea's published host port was removed so that the proxy is the only route to the application. Three tests were run: an authorized user, an authenticated but unauthorized user, and direct access to the backend.


### 1. Objectives

- Allow users who belong to /gitea-users.

- Deny authenticated users who do not belong to that group.

- Keep authentication mandatory before Gitea is reached.

- Remove direct access to Gitea through its host-published port.

- Keep Gitea reachable through Pomerium.


### 2. Policy change

Before editing, the Pomerium configuration was backed up to ~/zero-trust-backups/config.yaml.before-phase-6. The rule to replace was the temporary allow_any_authenticated_user: true, which let every authenticated user reach Gitea regardless of group.

```
policy:
  - allow:
      and:
        - authenticated_user: true
        - claim/groups: "/gitea-users"

pass_identity_headers: true
```

Both conditions must hold, so access is granted only to an authenticated member of the group. Pomerium was restarted after the change; its status and logs were checked and no configuration errors were reported.


### 3. Removing the direct path

Gitea had been published on the host-only address with 192.168.56.105:3000:3000. That mapping was deleted from the Gitea service in compose.yaml. Gitea still listens on port 3000 inside its container, so Pomerium reaches it over the Docker network. Gitea's public application URL was changed to https://gitea.zt.test/, and the container was recreated with Compose while its volume zt_gitea_data was kept.


### 4. Test results

The contrast between tests 1 and 2 is the central result. Both users proved their identity with a password and a one-time code, so authentication cannot explain the different outcomes. Only the group claim separates them, which is the distinction between authentication and authorization that the design set out to show. Test 3 shows that the policy cannot be sidestepped by addressing the backend directly.

Figure L: Gitea served to employee1 through the Pomerium route

Figure M: Pomerium 403 Forbidden page for employee2 at gitea.zt.test, with a request identifier

Figure N: docker port reports that no public port 3000 is published for the Gitea container

Evidence limits. Figure M is the strongest item: it shows the hostname, the Pomerium denial page and a request identifier that can later be matched to logs. Figure L is a cropped landing page without the address bar, and its navigation bar shows no signed-in user menu, so on its own it does not prove that employee1 was logged in. Figure N shows the Docker view of the port mapping, not a browser failing to connect, which is what the notes describe for test 3. The written test record supports all three results, but Figures L and N should be recaptured: a full-window screenshot of employee1's Gitea dashboard with the address bar and user name visible, and a browser error for http://192.168.56.105:3000. No test covered an unauthenticated visitor, even though requiring authentication is an objective of this phase.


### 5. State of the system after Phase 6


### 6. Security notes

- The policy is deny by default for everyone outside the group, since a route without a matching allow rule is refused.

- Authorization depends on the groups claim, so the Keycloak group mapper is now part of the security boundary and should be monitored for changes.

- Keycloak remains published on 192.168.56.105:8080 over HTTP, as the identity provider must be reachable by the browser; hardening it is still on the agenda.

- The denial carries a request identifier, which Phase 7 can use to correlate Pomerium logs in Splunk with what the user saw.

- Not yet tested: fail-closed behaviour when Pomerium or Keycloak is down, an unauthenticated request, and revocation after a user is removed from the group.


### 7. Phase 6 task checklist

- ☒ Back up the Pomerium configuration

- ☒ Replace the any-authenticated-user rule with the /gitea-users rule

- ☒ Restart Pomerium and check its logs

- ☒ Test employee1 (allowed)

- ☒ Test employee2 (denied with HTTP 403)

- ☒ Remove Gitea's host port publication and set the public URL

- ☒ Recreate Gitea without losing its volume

- ☒ Confirm port 3000 is no longer published

- ☐ Recapture Figures L and N with the address bar and user visible

- ☐ Test an unauthenticated request and a fail-closed scenario


## Phase 7: Log integration with Splunk

Phase 7 connected the Ubuntu server to the existing Splunk Enterprise instance on Windows, so that operating-system events and the output of Keycloak, Pomerium and Gitea can be searched in one place. The Splunk timestamps in the screenshots place this work on 24 November 2026. Test events from Ubuntu, Keycloak and Pomerium were found in the dedicated index, which means the pipeline works end to end for those sources. Detection rules are not built yet; they are the subject of Phase 8.


### 1. Objectives

- Connect Ubuntu to Splunk Enterprise on Windows over TCP 9997.

- Install and run the Linux Universal Forwarder as a service.

- Store lab telemetry in a dedicated index, zt_lab.

- Collect Ubuntu operating-system logs.

- Collect Keycloak authentication events, Pomerium access events and Gitea output.

- Verify that each source is searchable.


### 2. Existing Splunk environment

The Windows installation was reused, not reinstalled.


### 3. Network path

The host-only network was reachable, but the first TCP test from Ubuntu to port 9997 failed. A Windows Defender Firewall inbound rule was added that allows TCP 9997 only from the Ubuntu VM address (192.168.56.105). The connection then succeeded. This is stricter than the planned rule for the whole 192.168.56.0/24 network. The notes do not include a screenshot of the failed test or of the rule, so both rest on the written record.


### 4. Dedicated index

A Splunk index named zt_lab was created so that lab telemetry stays separate from other data. All five Ubuntu inputs and the container logs reach Splunk through it.


### 5. Universal Forwarder on Ubuntu

The forwarder package splunkforwarder-10.6.1.1-b2ae2962645c-linux-amd64.deb was installed under /opt/splunkforwarder and runs as the unprivileged account splunkfwd through a systemd unit, SplunkForwarder.service, enabled at boot. Figure O shows the unit enabled and reporting active.

Figure O: SplunkForwarder.service enabled and active on Ubuntu

The forwarding destination was set in /opt/splunkforwarder/etc/system/local/outputs.conf:

```
[tcpout]
defaultGroup = windows_splunk

[tcpout:windows_splunk]
server = 192.168.56.1:9997
```

After a restart, splunk list forward-server reported Active forwards: 192.168.56.1:9997. The data travels as plain TCP on the host-only network, without TLS.


### 6. Monitored log files

Five files were added in inputs.conf, all with index = zt_lab.


### 7. Verifying Ubuntu ingestion

A test message was written with logger -t ZT_LAB_TEST "Phase7 Ubuntu syslog forwarding test", confirmed in /var/log/syslog, and then searched in Splunk with index=zt_lab "Phase7 Ubuntu syslog forwarding test". Figure P shows the result.

Figure P: the Ubuntu test event found in Splunk index zt_lab

The path that was proven is: logger, rsyslog, Universal Forwarder, TCP 9997, Splunk Enterprise, index zt_lab. The search returned two events. One is the test message from /var/log/syslog. The other, from /var/log/auth.log, is the sudo grep command used to check the file, which contains the same phrase. A verification command is therefore itself recorded as an event, so future checks should use a token that the check command does not repeat.


### 8. Application logs

Keycloak, Gitea and Pomerium were switched to Docker's syslog logging driver so that their output goes to the local rsyslog service and, from there, into /var/log/syslog.

Each service uses driver: syslog with the options syslog-address: unixgram:///dev/log, syslog-facility: daemon and its own tag. The Compose file was validated, the three containers were recreated and their data volumes were kept. All three were confirmed running with the syslog driver. Figure Q shows a search for the three tags returning 92 events in 15 minutes.

Figure Q: search for the three application tags returning 92 events in 15 minutes

Because the output travels through /var/log/syslog, the application events share the syslog sourcetype and are told apart only by the tag in the event text. Detection searches in Phase 8 must therefore filter on the tag. The visible events in Figure Q are a Keycloak startup line and the sudo grep command again; Gitea events are not visible in any supplied screenshot, so Gitea ingestion rests on the notes alone.


### 9. Keycloak authentication events

The jboss-logging listener was enabled for the realm zero-trust-lab and user events are saved for 7 days (Figures R and S).

Figure R: jboss-logging event listener enabled for the zero-trust-lab realm

Figure S: user event saving enabled with a 7-day expiration

Two environment variables were added to the Keycloak service so that events appear at levels the normal server log collects: KC_SPI_EVENTS_LISTENER__JBOSS_LOGGING__SUCCESS_LEVEL: info and KC_SPI_EVENTS_LISTENER__JBOSS_LOGGING__ERROR_LEVEL: error. After the container was recreated, both effective values were read back inside it.

A test with employee2 produced the pair of events shown in Figures T and U: a wrong password, then a correct login with MFA.

Figure T: Keycloak LOGIN_ERROR event for employee2 in Splunk

Figure U: Keycloak LOGIN event for employee2 in Splunk

The failure was followed by a success 47 seconds later for the same account, which is the pattern a "successful login after failures" rule would look for. The recorded address is the Windows host, because the browser runs there, so it identifies the workstation and not a remote attacker. The search for the successful login matched three events and the screenshot shows only the newest.


### 10. Pomerium access logs

Pomerium writes one JSON line per request, including method, authority, path, upstream cluster, response code and details, request identifier, duration and forwarded client address.

Figure V: Pomerium access log, HTTP 200 via_upstream for a Gitea asset

Figure W: Pomerium access log, HTTP 403 ext_authz_denied for gitea.zt.test

The 200 shows Pomerium forwarding a request to the Gitea upstream. It is a stylesheet request, so it demonstrates the proxy path and does not by itself identify an employee. The 403 shows the external authorization check refusing a request for gitea.zt.test, with no upstream cluster because the request never reached Gitea. Neither line records which user made the request. Attributing a denial to employee2 needs the request identifier from the denial page (Figure M showed e77fc2f6-7d79-43e6-a73b-dcfb225f03ad) or a time-based join with Keycloak events. That identifier was not searched in Splunk in this phase, and doing so is a good first test for Phase 8.


### 11. Ingestion totals

These counts come from the notes' final source-and-sourcetype search, and no screenshot of that search was supplied. The large dpkg and kernel counts suggest that existing file contents were indexed from the start, but the notes do not say so. The totals show breadth of collection and should not be read as a rate of activity.


### 12. State of the system after Phase 7


### 13. Security notes

- Forwarding uses plain TCP on an isolated host-only network. TLS between forwarder and indexer is on the hardening agenda.

- The forwarder runs without root. The notes do not record how splunkfwd was given read access to protected files such as /var/log/auth.log; document it, since it is a privilege decision.

- Keycloak events contain usernames, user identifiers and addresses. Passwords are not logged, but access to the index should still be limited.

- Logs are only evidence if they are kept intact, so protecting zt_lab and its retention settings matters for Phase 8.


### 14. Phase 7 task checklist

- ☒ Verify the Windows Splunk installation and the receiving port

- ☒ Allow TCP 9997 from the Ubuntu VM only

- ☒ Create the zt_lab index

- ☒ Install and enable the Universal Forwarder as splunkfwd

- ☒ Configure outputs.conf and confirm the active forward

- ☒ Configure five monitored files in inputs.conf

- ☒ Verify a test event in Splunk

- ☒ Route Keycloak, Gitea and Pomerium output to rsyslog with tags

- ☒ Enable and verify Keycloak login events

- ☒ Verify Pomerium 200 and 403 access events

- ☐ Capture a Gitea event, the final totals search and the firewall rule

- ☐ Search the Phase 6 denial request identifier in Splunk


## System architecture


### Baseline after Phase 1

Windows and Ubuntu communicate over the private 192.168.56.0/24 host-only network, while the VM reaches the internet through NAT.

lab architecture after Phase 1 · 2 hosts, 2 networks

The dashed arrow marks log forwarding to Splunk, which is planned but not yet configured or tested.


### State after Phase 4

The identity provider and the protected application now run on separate networks, and the only component designed to join both is not yet deployed.

system state after Phase 4 · 2 networks, 2 services, 1 planned proxy

Until Pomerium is configured, the browser can still reach Gitea directly on port 3000 (dashed path). That exposure exists only for installation and testing, and removing it is the test of whether the proxy really is the sole entry point.


### State after Phase 5

Pomerium is deployed on both networks and authenticates users through Keycloak over locally trusted TLS. The solid path is the one verified in this phase.

system state after Phase 5 · 3 services, proxy deployed, direct path still open

The dashed path is the remaining weakness: a browser can still reach Gitea directly on port 3000 without passing through Pomerium. Phase 6 must close it, because a proxy that can be bypassed does not enforce anything.


### State after Phase 6

Pomerium now requires both an authenticated session and membership of /gitea-users, and Gitea has no published host port. The only route to the application passes through the policy decision.

system state after Phase 6 · group policy enforced, direct path removed

The diagram shows the configured state. The remaining untested cases are an unauthenticated request, fail-closed behaviour when a component is down, and revocation after a user is removed from the group.


### State after Phase 7

The three services now write to rsyslog, and a Universal Forwarder on Ubuntu sends the collected files to Splunk on the Windows host over TCP 9997.

system state after Phase 7 · log forwarding to Splunk added

Windows endpoint and Sysmon telemetry are not yet part of the verified pipeline. Phase 8 will cover them together with the detection rules.


## Issues, mitigations and lessons learned

This log grows with each phase. Newest entries go at the top.


## Security analysis and hardening agenda

This lab is for isolated learning, not production, and the Docker setup so far is infrastructure preparation only.

Notes from Phase 1

- Docker group membership is effectively root access, so do not grant it casually on shared systems.

- Never commit passwords, database credentials, OIDC client secrets, tokens or private keys to GitHub. Keep them in .env files excluded by .gitignore.

- Do not expose internal services directly to the public internet.

- Splunk port 9997 listens on 0.0.0.0 on the Windows host, so it needs a firewall restriction.

Hardening to-do

- ☒ Restrict Windows Firewall inbound TCP 9997 (done in Phase 7, to the Ubuntu VM address only; capture a screenshot of the rule)

- ☐ Protect forwarder traffic with TLS between the Universal Forwarder and Splunk, which currently uses plain TCP on the host-only network

- ☐ Record how splunkfwd reads protected logs, and keep its permissions minimal

- ☐ Restrict access to the zt_lab index and set its retention so evidence is not lost or altered

- ☐ Set a static or reserved host-only IP for the Ubuntu VM (192.168.56.105) so configs do not break

- ☐ Stop enp0s8 from adding a competing default route (dhcp4-overrides: use-routes: false)

- ☒ Plan lab hostnames and hosts-file entries (done in Phase 3)

- ☒ Issue locally trusted TLS for the Pomerium hostnames (done in Phase 5; mkcert CA, certificate valid to 23 February 2029)

- ☒ Generate Pomerium secrets and signing key with restrictive permissions, kept in .env and out of Git (done in Phase 5)

- ☒ Store the Pomerium OIDC client secret privately (done in Phase 5)

- ☐ Bind published container ports to the host-only IP (Keycloak 8080 and Pomerium 443 are bound; Gitea is no longer published)

- ☒ Replace the temporary allow_any_authenticated_user policy with a rule requiring the gitea-users group (done in Phase 6)

- ☒ Remove the direct Gitea port publication (3000) and test that the backend is unreachable directly (done in Phase 6; recapture the browser failure)

- ☐ Consider making zt-app-net an internal network and publishing only Pomerium's port

- ☐ Decide whether Gitea should trust identity headers from Pomerium, and restrict that trust to the proxy

- ☐ Test an unauthenticated request, fail-closed behaviour and revocation after a user is removed from the group

- ☐ Disable Gitea's built-in SSH server (GITEA__server__DISABLE_SSH), which listens on port 22 inside the container but is not published

- ☒ Create .gitignore (done in Phase 2)

- ☒ Keep Keycloak admin credentials in a chmod 600 .env (done in Phase 3)

- ☐ Add .env.example with placeholder values only

- ☐ Document how to regenerate the certificates and keys, since *.pem is git-ignored

- ☐ Remove the lab CA from the Windows trust store when the lab is retired; the CA private key stays only on the Ubuntu VM

- ☐ Move Keycloak from development mode over HTTP to a hardened HTTPS setup if the lab is ever exposed

- ☐ Back up the zt_keycloak_data and zt_gitea_data volumes, since a volume is not a backup

- ☐ Take a VirtualBox snapshot as a clean baseline

- ☐ Monitor host RAM: Keycloak, Gitea and Pomerium use about 835 MiB of the 3.8 GiB VM, and the forwarder adds to it


## Remaining work

Phases 1 to 7 are done: the infrastructure, the Docker foundation, the Keycloak identity setup, the Gitea application, the Pomerium proxy, group-based access enforcement and log forwarding to Splunk. Next is Phase 8, where detection rules will be written and tested against the collected events.

Phase 2 tasks

- ☒ Design Docker networks

- ☒ Configure persistent volumes

- ☐ Prepare environment files

- ☒ Establish secure configuration practices (.gitignore in place)

- ☒ Create the Docker Compose foundation (services are added from Phase 3)

- ☐ Add container health checks

- ☐ Configure container restart policies

Later phases


### Evaluation plan: test matrix

The security claims of the project will rest on the following tests. All are planned, none has been run, and each will be reported with its evidence.


## Limitations and threats to validity

- The lab is a single 8 GB host running one 4 GB VM, so it demonstrates a design and does not measure performance or scale.

- Keycloak runs in development mode over HTTP, and Gitea uses SQLite. Both suit an isolated lab and neither is a production configuration.

- Name resolution relies on the Windows hosts file, not a real DNS service.

- A single enforcement point is a single point of failure, and no high availability is attempted.

- Only two test identities exist, so the policy is tested on two cases and not on a realistic user population.

- Results come from one configuration and should not be generalised to other products or versions.


## References

- Rose, S., Borchert, O., Mitchell, S. and Connelly, S. (2020). Zero Trust Architecture. NIST Special Publication 800-207. National Institute of Standards and Technology.

- Sakimura, N., Bradley, J., Jones, M., de Medeiros, B. and Mortimore, C. (2014). OpenID Connect Core 1.0. OpenID Foundation.

- Hardt, D. (ed.) (2012). The OAuth 2.0 Authorization Framework. RFC 6749. Internet Engineering Task Force.

- M'Raihi, D., Machani, S., Pei, M. and Rydell, J. (2011). TOTP: Time-Based One-Time Password Algorithm. RFC 6238. Internet Engineering Task Force.

- Keycloak Project. Keycloak Documentation, version 26.8.2. Gitea. Gitea Documentation, version 28.4.0. Pomerium. Pomerium Documentation, version v0.34.1. Docker. Docker Engine and Docker Compose Documentation. Splunk. Splunk Enterprise and Universal Forwarder Documentation, forwarder 10.6.1.1.

CISA (2023). Zero Trust Maturity Model, Version 2. Cybersecurity and Infrastructure Security Agency.