# GCE

**SSH port forwarding**

    gcloud compute --project "project-name" ssh --zone "us-central1-c" --ssh-flag="-L" --ssh-flag="5005:localhost:5005" "instance-name"

**Get Startup scripts**

    gcloud compute instances describe --zone us-central1-f  instance-name

**Run Startup scripts**

    sudo google_metadata_script_runner --script-type startup

Results:

* CentOS and RHEL: `/var/log/messages`
* Debian: `/var/log/daemon.log`
* Ubuntu 14.04, 16.04, and 16.10: `/var/log/syslog`
* SLES 11 and 12: `/var/log/messages`

# GCS

**Delete a bucket**

If empty (safer): `gsutil rb gs://bucket` 

If NOT empty: `gsutil rm -r gs://bucket`