# Resources

## Folders

* [Four levels maximum](https://cloud.google.com/resource-manager/docs/creating-managing-folders#before_you_begin)
  * Two level recommended

# Networking

* [VPC Resource Quotas](https://cloud.google.com/vpc/docs/quota)
  * Per project
  * Shared VPC project limits
  * Per network
  * VPC Network Peering limits

* Latency:
  * [Best practices for Compute Engine regions selection](https://cloud.google.com/solutions/best-practices-compute-engine-region-selection)
    * Locations within regions tend to have round-trip network latencies of <1ms in the 95th percentile.
  * [GCP Ping](http://www.gcping.com/) Browser to GCP region test.
  * [GCP Inter-Region Latency](http://www.gcloudping.com/) GCP region to region test.
  * [Google Cloud Latency between Regions](https://geekflare.com/google-cloud-latency/).

## Shared VPC

* Ineligible resources
  * [Ineligible resources](https://cloud.google.com/vpc/docs/shared-vpc#ineligible_resources)
    * App Engine Flexible
  * [Serverless VPC Access](https://cloud.google.com/vpc/docs/configure-serverless-vpc-access)
  * [Cloud Filestore](https://cloud.google.com/filestore/docs/architecture#networking) **Seems like it can work as long as both Filestore and VM are in same project**
  * [Cloud Memorystore](https://cloud.google.com/memorystore/docs/redis/networking#limited_and_unsupported_networks) **Must be deployed in host project**
  
## GCE

* 2 Gbits/second (Gbps) per core . 1 Gbps minimum. Shared by network/disk. [Network Egress](https://cloud.google.com/compute/docs/machine-types#network_bandwidth)
  * Theoretical maximum of 16 Gbps on **8 core** machine
  * Theoretical maximum of 32 Gbps on **16 core** machines with Skylake + processors

* 25 peering per network. 15,500 instances total. [VPC peering limits](https://cloud.google.com/vpc/docs/using-vpc-peering#limits)

* 100 Max Shared VPC service projects. [Shared VPC limits](https://cloud.google.com/vpc/docs/shared-vpc#quota)

## Cloud Router

* [Quotas & Limits](https://cloud.google.com/router/quotas)
  * Unique destinations for learned routes (same region **or** different regions): 100 