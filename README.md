# Chaos Engineering Lab on Azure

I broke a test server on purpose to see how it behaves under three kinds of failure: full CPU, a slow network and a full disk. The Linux VM, its network and firewall rules are created with Terraform; the failures are injected with stress-ng, Pumba and fallocate, and watched in Azure Monitor and with standard Linux tools.

Based on the chaos engineering guide from [mzazon/cloud-projects](https://github.com/mzazon/cloud-projects/tree/main/azure/chaos-engineering-resilience-testing).

![Architecture](screenshots/scheme.jpeg)

## What it does

- Terraform (`code/terraform`) creates a resource group, virtual network, a Network Security Group that allows SSH only from one admin address, a public IP and an Ubuntu VM with key based login.
- `code/scripts/deploy.sh` runs on the VM: it installs stress-ng and Docker and pulls the nginx and Pumba images. The nginx container (`victim-web`) is started by hand before the network test (see Run it).
- A GitHub Actions workflow checks the Terraform code with `terraform fmt` and `terraform validate`.

## The three experiments

| Failure | Command | What I saw |
|---|---|---|
| CPU at 100% | `stress-ng --cpu 0 --timeout 60s` | `top` showed 99.8% CPU on all cores, the system stayed responsive over SSH |
| Network delay | `docker run -it --rm -v /var/run/docker.sock:/var/run/docker.sock gaiaadm/pumba:1.6.0 netem --duration 1m delay --time 3000 victim-web` | `curl` to the nginx container took about 3 seconds longer for 60 seconds, then went back to normal |
| Full disk | `fallocate -l 25G chaos_disk_hog.img && sleep 60 && rm chaos_disk_hog.img` | `df -h` showed the root disk at 95%, space came back after the file was removed |

![CPU stress test](screenshots/chaos-cpu-stress-test.png)

## Run it

You need the Azure CLI (`az login`), Terraform and an RSA SSH key pair (the azurerm provider version used here accepts only RSA keys).

```bash
cd code/terraform
terraform init
terraform apply -var="my_ip=<your public IP>" -var="ssh_public_key=$(cat ~/.ssh/id_rsa.pub)"   # SSH is allowed only from this address; prints the VM IP at the end
scp ../scripts/deploy.sh chaosuser@<vm-ip>:~
ssh chaosuser@<vm-ip> 'bash deploy.sh'
```

Log out and back in after `deploy.sh` so the Docker group change applies, then run the experiments above. Before the network test start the nginx container with `docker run -d --name victim-web -p 8080:80 nginx:1.30.9` and check it with `curl localhost:8080` on the VM. The NSG does not open port 8080, so the page is not reachable from the internet. Remove everything with `terraform destroy`.

## Security choices

I reviewed this repo again in December 2026 without deploying it, so this section is based on the code only. In this review I also gave the nginx and Pumba images fixed versions. I checked that both versions exist and that Pumba 1.6.0 accepts the command, but the result in the table above comes from my earlier run, with the versions from that time.

This is a cloud lab, not a certified or audited system. I used CIS Controls v8.1, NIST CSF 2.0 and ISO/IEC 27001:2022 (Annex A) as a checklist, starting with basic cyber hygiene (CIS IG1). In NIST terms the choices below are about Protect.

| What I did | Why this way | Based on |
|---|---|---|
| The NSG allows SSH only from the address in `my_ip`, and `my_ip` has no default value | With port 22 open to the whole internet, anyone could try to log in. Without a default, Terraform does not run until you give your own address | CIS 4.4, NIST PR.IR-01, ISO A.8.20 |
| Login only with an SSH key. The code sets no password, and password login stays off (provider default) | A password can be guessed, a key cannot. Only the public key goes to Azure, the private key stays on my computer | CIS 5.2, NIST PR.AA-01, ISO A.5.17 |
| Only Pumba gets `/var/run/docker.sock`, and only in the one 60 second test command (`--rm`) | Pumba has to tell Docker to slow down another container, so it needs the socket. The socket gives full control over Docker on this VM, which is as much as root, so it goes to one short command on a test VM that is deleted after the lab | CIS 5.4, NIST PR.AA-05, ISO A.8.2 |
| The whole setup is in Terraform, and every push and pull request to `main` runs `terraform fmt` and `terraform validate` | Moving to another region was a change in code, not clicking everything again, and nothing is changed by hand where git cannot see it | CIS 4.1, NIST PR.PS-01, ISO A.8.9 |

**Not covered here:** a fixed version of the VM image (Terraform takes the latest Ubuntu 22.04 image); limits on Docker access (Pumba and the `docker` group of `chaosuser` both have full control over Docker, there is no socket proxy or rootless Docker); log collection and alerts (nothing in the code collects logs, I watched the tests by hand).

## Problems I ran into

- **`SkuNotAvailable` and no capacity in West Europe.** I changed the region and VM size in Terraform and redeployed. Terraform replaced only what had to change.
- **SSH open to the whole internet by default.** I added an NSG rule that allows port 22 only from my own address.

## What I learned

- Watching a system while it fails tells you which metrics and alerts actually matter.
- How to read `top`, `df -h` and `syslog` during an incident.
- Keeping infrastructure in code makes it cheap to move to another region when one is full.
