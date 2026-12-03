# InfoScale VCS installation on RHEL

Fresh x86_64 clusters with matching RHEL releases across nodes. Use InfoScale
9.0 for RHEL 8.10 and InfoScale 9.1 for RHEL 9.4, 9.6, or 9.7. Check the exact
kernel and patch level in [Arctera SORT](https://sort.veritas.com/) before
choosing the media. Follow the [9.0 Linux release notes](https://www.veritas.com/support/en_US/doc/109864724-166315456-1#page=16)
or [9.1 Linux release notes](https://www.veritas.com/support/en_US/doc/109864724-170941310-1#page=16)
for prerequisites and supported combinations.

1. Copy the example inventory to a private inventory. Set the installer node
   names, exact release and booted kernel. The first host is the lead node.
2. Stage the verified vendor media on the lead node. Set up the installer’s
   required privileged SSH access from that node to its peers. Ansible must
   also reach and elevate on each node.
3. For an unattended install, generate a matching vendor response file and
   review its node list, edition, license and configuration choices. Stage
   it on the lead node with root ownership and mode 0600. Keep it out of Git.
4. Run precheck and review the vendor output and log before enabling install.

```sh
ansible-playbook -i inventory.yml install-infoscale.yml
ansible-playbook -i inventory.yml install-infoscale.yml -e vcs_install=true
```

The playbook runs the vendor installer once from the lead node. An existing
VRTSvcs package on any node stops installation. After an interrupted install,
review the vendor logs and recovery instructions before retrying. Complete
cluster configuration through the vendor workflow if the response file only
installs packages. Confirm LLT/GAB membership, fencing, VCS status and application
health before handing over the cluster.

Ansible syntax and inventory were checked locally. A live RHEL cluster is needed
to verify installation and cluster behavior.
