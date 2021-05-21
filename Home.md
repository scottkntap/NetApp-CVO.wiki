# Setting up CVO in GCP


``gcloud compute networks create [VPC_NAME] --project=[PROJECT_NAME] --description=VPC\ for\ CVO\ deployments --subnet-mode=custom --mtu=1460 --bgp-routing-mode=regional