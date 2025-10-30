```sh
gcloud compute instances create instance-20251030-114758 \
    --project=namsic-develop \
    --zone=asia-northeast3-a \
    --machine-type=e2-medium \
    --network-interface=stack-type=IPV4_ONLY,subnet=default,no-address \
    --maintenance-policy=MIGRATE \
    --provisioning-model=STANDARD \
    --service-account=devbox@namsic-develop.iam.gserviceaccount.com \
    --scopes=https://www.googleapis.com/auth/cloud-platform \
    --tags=devbox \
    --create-disk=auto-delete=yes,boot=yes,device-name=instance-20251030-114758,image=projects/rocky-linux-cloud/global/images/rocky-linux-10-optimized-gcp-v20251017,mode=rw,size=20,type=pd-balanced \
    --create-disk=auto-delete=yes,device-name=disk-20251030-115900,mode=rw,name=disk-20251030-115900,size=100,type=pd-balanced \
    --no-shielded-secure-boot \
    --no-shielded-vtpm \
    --no-shielded-integrity-monitoring \
    --labels=goog-ec-src=vm_add-gcloud \
    --reservation-affinity=any
```