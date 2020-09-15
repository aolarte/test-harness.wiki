
## Upgrades

* It is **not** possible to disable master auto upgrades. [source](https://cloud.google.com/kubernetes-engine/docs/how-to/upgrading-a-cluster#disabling_cluster_auto-upgrades)
* It is possible to disable node auto upgrades. [source](https://cloud.google.com/kubernetes-engine/docs/how-to/node-auto-upgrades#disable)
  * If rotated, nodes will be recreated with the same version as the master

## Releases

Three channels: [source](https://cloud.google.com/kubernetes-engine/docs/concepts/release-channels#channels)

* Rapid: Several weeks after upstream open source GA
* Regular (**default**): 2-3 months after releasing in Rapid
* Stable: 2-3 months after releasing in Regular.

## Workload Identity

To test:

    kubectl run -it \
      --image google/cloud-sdk:slim \
      --serviceaccount SERVICE-ACCOUNT \
      --namespace NAMESPACE \
      workload-identity-test

Then run: `gcloud auth list`