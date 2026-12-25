# vcf9-vm-gitops-lab

GitOps for plain old VMs on VMware Cloud Foundation 9: VM Service
(`vmoperator.vmware.com/v1alpha5`) consumed through a VCF Automation
All Apps namespace, reconciled from this repo by Argo CD.

Companion repo for two articles on [rutgerblom.com](https://rutgerblom.com):

- [GitOps for VMs on VCF 9](https://rutgerblom.com/2026/10/27/gitops-for-vms-on-vcf-9/):
  `web01` as code. The tag
  [`gitops-for-vms`](https://github.com/rutgerblom/vcf9-vm-gitops-lab/tree/gitops-for-vms)
  holds the repo as it was for that article.
- GitOps for vDefend Firewall Rules on VCF 9: a firewall rule for `web01`, and
  two clients to test it with. Link added when the article is published.

## Layout

| Path | Purpose | Synced by Argo CD |
| --- | --- | --- |
| `vms/web01.yaml`, `vms/web01-cloudinit.yaml`, `vms/web01-svc.yaml` | The `web01` VM: VirtualMachine, cloud-init Secret and load balancer | Yes |
| `vms/web01-firewall.yaml` | vDefend firewall policy (`SecurityPolicy`) that blocks all inbound traffic to `web01` | Yes |
| `vms/client01.yaml`, `vms/client02.yaml` | Two small VMs that test the firewall policy | Yes |
| `policies/` | Kyverno policy, checked with the Kyverno CLI before merge | No |
| `argocd/application.yaml` | The Argo CD Application that points at `vms/` | No |
| `argocd/argocd-exclusions.yaml` | Patch that lets Argo CD manage `SecurityPolicy` objects, which the GitOps service excludes by default | No |
| `argocd/`, other files | Argo CD instance, RBAC and ManagedEntity for the Supervisor Service, used in the first article | No |

## Using it in your own lab

1. Replace `kubevm-lab-n2j2y` with your own namespace name. VCF Automation
   adds a random suffix when it creates the namespace.
2. Set `imageName` to an image from `kubectl get vmi` and `storageClass` to the
   storage class assigned in your namespace class.
3. Put your own SSH public key in `vms/web01-cloudinit.yaml`, `vms/client01.yaml`
   and `vms/client02.yaml`.
4. Validate: `kubectl apply --dry-run=server -f vms/`
5. Check policy: `kyverno apply policies/require-vm-expiry.yaml --resource vms/web01.yaml`

Never commit passwords, tokens or private keys to this repo.
