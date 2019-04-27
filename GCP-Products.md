
# IAM Conflict accounts

What are they?
A consumer user already using an email address that you would like to provision as an organization-managed user
How they occur
Before your organization became a Google Cloud customer, a user signed in to use Google services as a consumer user
What to do
Proactively identify conflict accounts using the transfer tool for unmanaged users
https://admin.google.com/AdminHome#ConsumerInvite:

Consider whether a conflict account is a semi-official account using Google business services such as AdWords or DoubleClick, or published marketing materials in YouTube 
Options
For accounts that should become organization-managed, request the user to join the domain. Do not invite users using business services to join your domain!

Once an email address has been provisioned as a user, group, or alias in the Cloud Identity admin console, any consumer user using the same address will be "evicted" and will be prompted to select a new email address for their consumer identity.

# Internal LB

A node in the IG for an LB **can't** access the LB if it's unhealthy. Removing the instance from the IG allows it to access the ILB.

# Cloud Armor

[Cloud Armor](https://cloud.google.com/armor/): DDoS / Rules / etc.