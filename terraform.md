# Best Practices

[Best Practices examples](https://github.com/hashicorp/best-practices/tree/master/terraform/modules/google)

* Use underscores for Terraform names
* Some GCP resources can use underscores, so use hyphens


# GCP

Export current project as Terraform:

gcloud beta resource-config bulk-export \
  --project=PROJECT_ID \
  --resource-format=terraform