# Junos automation lab
![Config checks](https://github.com/Jaymeaz/junos-automation-lab/actions/workflows/check.yml/badge.svg)


Generates Junos configs from data, keeps them in Git and deploys them with Ansible. If a change breaks BGP, the routers roll themselves back.

## Why I built it

I'm a senior network engineer. I've worked with a process where Junos configs were generated from a spreadsheet and tracked in Git, but deployed by hand. It gave us consistent configs, but the checks and rollback depended on the person making the change, and the tool was hard for others to learn.

This lab rebuilds that process with widely used tools and automates the missing step.

| Before | In this lab |
|---|---|
| Spreadsheet | YAML files in `host_vars/` |
| Custom config generator | Jinja2 template |
| Generated configs in Git | `build/` |
| Deployed by hand | Ansible with commit confirmed |

## The network

Four Juniper cRPD routers running in Containerlab, with eBGP between the core and each edge.

```mermaid
graph TD
    core1["core1<br/>AS 65000"]
    edge1["edge1<br/>AS 65001"]
    edge2["edge2<br/>AS 65002"]
    edge3["edge3<br/>AS 65003"]
    core1 --- edge1
    core1 --- edge2
    core1 --- edge3
```

## How a change works

1. Edit the data and run `01-build.yml` to generate the configs.
2. Review the change with `git diff`, then preview it against the routers with `--check --diff`.
3. Run `02-deploy.yml`, which:
   - saves a timestamped backup of each router
   - commits with a 5-minute rollback timer
   - checks that every BGP peer in the data is established
   - confirms the commit only if every router passes

The timer runs on the router, not in Ansible, so it still works if a change cuts off management access.

## Testing the rollback

I gave edge1 the wrong AS number for core1 and deployed it.

| Time (UTC) | What happened |
|---|---|
| 19:36:42 | edge1 committed the bad config with a 5-minute timer |
| About 2 minutes later | The BGP check failed on edge1 **and** core1, so nothing was confirmed |
| 19:41:43 | edge1 restored its previous config by itself, and BGP came back |

What I learned:

- **Check the neighbours too.** core1's config hadn't changed, but it lost the session as well.
- **Keep every backup.** Backups originally used one fixed file name, so a recovery run overwrote the good copy with the bad config. Each run now saves its own.

## Adding a site

edge3 was added using only data: one new `host_vars` file, an inventory entry, a neighbour on core1 and its place in the lab topology. The template and playbooks didn't change.

## Run it

You need a Linux machine or VM with Docker, Containerlab and Ansible, plus a cRPD image from Juniper, which isn't included here. I run it on an Apple silicon MacBook using an OrbStack Linux VM and the ARM64 image.

```
pipx install --include-deps "ansible==13.*"
pipx inject ansible ncclient jxmlease xmltodict paramiko

sudo docker load -i <crpd-image>.tgz
sudo docker tag <loaded-image-name> crpd:lab

sudo containerlab deploy -t topology.clab.yml
ansible-playbook 01-build.yml
ansible-playbook 02-deploy.yml --check --diff
ansible-playbook 02-deploy.yml
```

Give the routers about 30 seconds to start before deploying. Tested with cRPD 26.2R1.7, Containerlab 0.83.0 and Ansible 13.8.0.

## Limits and next steps

- The password in `group_vars` is Containerlab's public default for throwaway routers. Real credentials belong in Ansible Vault or a secrets manager.
- The post-check only looks at BGP session state. Next: compare route counts before and after.
- Every pull request is linted and rebuilt automatically, and cannot merge unless the configs match the data.
- Next: connect a Kubernetes cluster and advertise a service into the fabric with BGP.
