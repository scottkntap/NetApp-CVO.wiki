# Setting up CVO in GCP

## Pre-requisites to setting up Cloud Manager and CVO in Google Cloud Platform:
1. Create a project within GCP: 
2. Enable the required API's in your project
3. Create a custom role for the user who will deploy the connector:  [https://cloud.google.com/iam/docs/creating-custom-roles#iam-custom-rol es-create-gcloud](https://cloud.google.com/iam/docs/creating-custom-roles#iam-custom-roles-create-gcloud)
> 1. Create Roles from role definition files on the NetApp website:  [https://occm-sample-policies.s3.amazonaws.com/Setup_As_Service_3.7.3_GCP.yaml](https://occm-sample-policies.s3.amazonaws.com/Setup_As_Service_3.7.3_GCP.yaml)
4. Assign Roles to user accounts

``gcloud compute networks create [VPC_NAME] --project=[PROJECT_NAME] --description=VPC\ for\ CVO\ deployments --subnet-mode=custom --mtu=1460 --bgp-routing-mode=regional``