```sh
gcloud compute instances create devbox \
    --project=namsic-develop \
    --zone=asia-northeast3-a \
    --machine-type=e2-medium \
    --network-interface=address=35.216.32.213,network-tier=STANDARD,stack-type=IPV4_ONLY,subnet=default \
    --metadata=enable-oslogin=true \
    --maintenance-policy=MIGRATE \
    --provisioning-model=STANDARD \
    --service-account=devbox@namsic-develop.iam.gserviceaccount.com \
    --scopes=https://www.googleapis.com/auth/cloud-platform \
    --tags=devbox \
    --create-disk=auto-delete=yes,boot=yes,device-name=devbox,image=projects/debian-cloud/global/images/debian-12-bookworm-v20251111,mode=rw,size=64,type=pd-balanced \
    --no-shielded-secure-boot \
    --no-shielded-vtpm \
    --no-shielded-integrity-monitoring \
    --labels=goog-ec-src=vm_add-gcloud \
    --reservation-affinity=any
```