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

## Shared VPC

* Ineligible resources
  * [Ineligible resources](https://cloud.google.com/vpc/docs/shared-vpc#ineligible_resources)
    * App Engine Flexible
  * [Serverless VPC Access](https://cloud.google.com/vpc/docs/configure-serverless-vpc-access)
  * [Cloud Filestore](https://cloud.google.com/filestore/docs/architecture#networking) **Seems like it can work as long as both Filestore and VM are in same project**
  * [Cloud Memorystore](https://cloud.google.com/memorystore/docs/redis/networking#limited_and_unsupported_networks) **Must be deployed in host project**
  
## GCE

* 2 Gbits/second (Gbps) per core (theoretical maximum of 16 Gbps on **8 core** machine). 1 Gbps minimum. Shared by network/disk.

* 25 peering per network. 15,500 instances total. [vpc peering limits](https://cloud.google.com/vpc/docs/using-vpc-peering#limits)

* 100 Max Shared VPC service projects. [shared vpc limits](https://cloud.google.com/vpc/docs/shared-vpc#quota)

## Cloud Router

* [Quotas & Limits](https://cloud.google.com/router/quotas)
  * Unique destinations for learned routes (same region **or** different regions): 100 