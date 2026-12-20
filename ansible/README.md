# Notes, in progress

To edit the vault, run `ansible-vault edit inventory/group_vars/local/vault.yml`. If needing to create, run `ansible-vault create inventory/group_vars/<group that the vault applies to>/vault.yml`

Tailscale auth key needs 
Settings > Trust credential > OAuth (create or edit) > Keys > Auth Keys Read and Write, add tag tag:dns
# Context and Relevant Decision Points

Because the DietPi Pihole is running on a RaspberryPi 0 2W, it was easier to modify the image to set the root password and the ssh config from there, rather than doing so after boot. As such, the Ansible `pihole.yml` playbook assumes that ssh already works.