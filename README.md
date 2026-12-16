# Junos automation lab

One core router and two edge routers running Juniper cRPD, with BGP between them. Configs are generated from data, kept in Git and deployed by Ansible using commit confirmed.

| Spreadsheet process | This lab |
|---|---|
| Excel sheet | `host_vars/*.yml` |
| Config generator | `templates/router.conf.j2` and `01-build.yml` |
| Generated configs in Git | `build/*.conf` |
| Deployed by hand | `02-deploy.yml` |

## Set up

Written for a MacBook with an Apple chip.

1. Create a free Juniper account and download cRPD, choosing **Docker Tarball - ARM64**. Juniper may take time to approve access, so do this first. Check whether your version needs a trial licence for BGP.

2. On the Mac, install [OrbStack](https://orbstack.dev), then create and enter a Linux VM:

   ```
   orb create ubuntu netlab
   orb -m netlab
   ```

   Run everything below inside that VM.

3. Install Docker, containerlab and Ansible. The first command runs containerlab's own install script, so read it first if you prefer:

   ```
   curl -sL https://containerlab.dev/setup | sudo -E bash -s "all"
   sudo apt install -y pipx git
   pipx install --include-deps "ansible==13.*"
   pipx inject ansible ncclient jxmlease xmltodict paramiko
   pipx ensurepath
   ```

   Close the VM shell and open it again.

4. Your Mac's files are visible in the VM under `/Users`. Load the image and give it a short name:

   ```
   sudo docker load -i /Users/<you>/Downloads/<crpd-file>.tgz
   sudo docker tag <name:tag printed by the last command> crpd:lab
   sudo docker image inspect crpd:lab -f '{{.Architecture}}'
   ```

   The last command should print `arm64`.

5. Copy this folder into the VM and start the lab:

   ```
   cp -r /Users/<you>/Downloads/junos-lab ~/
   cd ~/junos-lab
   sudo containerlab deploy -t topology.clab.yml
   ```

6. Log in to a router with `ssh root@172.20.30.11` (password `clab123`), then type `cli`.

If you have a licence file, add `license: <path>` under `juniper_crpd` in `topology.clab.yml` before you deploy.

## Exercises

1. **Build:** run `ansible-playbook 01-build.yml` and read the files in `build/`.
2. **Track it:** run `git init`, then `git add .` and `git commit -m "First build"`.
3. **Preview:** run `ansible-playbook 02-deploy.yml --check --diff`.
4. **Deploy:** run `ansible-playbook 02-deploy.yml`, then look at `show bgp summary` on core1.
5. **Prove idempotence:** deploy again. It should report `changed=0`.
6. **Test the rollback:** change edge1's peer `asn` to a wrong number, then build and deploy. The BGP check should fail after about two minutes. The commit is never confirmed, so the routers that changed roll back when the 5-minute timer ends. Check with `show system commit` and `show bgp summary`, then undo your edit and build again.

## What cRPD can't do

cRPD is the Junos routing engine and CLI without the hardware side. Use it for BGP, policy and the automation workflow. VLANs, switching, firewall filters and `ge-` interfaces need real devices or an Intel/AMD machine running vJunos.

## Shut down

```
sudo containerlab destroy -t topology.clab.yml --cleanup
```

This deletes the routers and anything configured on them.
