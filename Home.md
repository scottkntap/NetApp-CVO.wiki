# Setting up CVO in GCP

## Pre-requisites to setting up CVO in Google Compute Cloud:
1. Create Roles from role definition files on the NetApp website
2. Assign Roles to user accounts

`gcloud compute networks create [VPC_NAME] --project=[PROJECT_NAME] --description=VPC\ for\ CVO\ deployments --subnet-mode=custom --mtu=1460 --bgp-routing-mode=regional`