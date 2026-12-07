# network-ops-ee2

Network ops EE for Parasol device onboarding

## What's included

### Ansible collections

| Collection | Version | Source |
|---|---|---|
| amazon.ai | - | Private Automation Hub (rh-certified) |

### Python packages

- `paramiko`

### System packages

- `git`

## Details

- **Tags:** `execution-environment`

- **Image registry:** `user1-aap-user1-aap.apps.cluster-8hpnd.dyn.redhatworkshops.io/parasol/network-ops-ee:latest`

## Use this execution environment

If your EE uses collections from private sources (Automation Hub, private automation hub), update the token settings in `ansible.cfg` before building.


Log in to the registry and pull the image:

```bash
podman login user1-aap-user1-aap.apps.cluster-8hpnd.dyn.redhatworkshops.io
podman pull user1-aap-user1-aap.apps.cluster-8hpnd.dyn.redhatworkshops.io/parasol/network-ops-ee:latest
```

If the registry uses a self-signed certificate, you may need to append `--tls-verify=false` to each `podman` command.

To use it in Ansible Automation Platform:

1. Go to **Automation Execution** > **Infrastructure** > **Execution Environments**.
2. Click **Create execution environment** and enter the image URL: `user1-aap-user1-aap.apps.cluster-8hpnd.dyn.redhatworkshops.io/parasol/network-ops-ee:latest`
3. Select this execution environment in your job templates.

## Build details

- **Base image:** `registry.redhat.io/ansible-automation-platform/ee-minimal-rhel8:2.18`
- **Definition file:** `network-ops-ee2.yml`
- **Template file:** `network-ops-ee2-template.yml` - import this into Ansible automation portal to let others create EEs from the same starting point.

To make changes, use this EE's template in Ansible automation portal or rebuild manually with `ansible-builder` and the definition file.
