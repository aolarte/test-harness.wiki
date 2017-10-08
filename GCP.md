# GCE

**SSH port forwarding**

    gcloud compute --project "project-name" ssh --zone "us-central1-c" --ssh-flag="-L" --ssh-flag="5005:localhost:5005" "instance-name"

**Get Startup scripts**

    gcloud compute instances describe --zone us-central1-f  instance-name