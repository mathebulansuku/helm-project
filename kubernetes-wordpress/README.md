# kubernetes-wordpress/README.md

# Kubernetes WordPress Setup

This project contains Kubernetes definition files for deploying a WordPress application with a MySQL database. It includes all necessary resources such as deployments, services, persistent volume claims, secrets, and an NGINX ingress.

## Project Structure

```
kubernetes-wordpress
├── manifests
│   ├── wordpress-deployment.yaml
│   ├── wordpress-service.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── wordpress-pvc.yaml
│   ├── mysql-pvc.yaml
│   ├── secrets.yaml
│   └── ingress.yaml
├── .env
└── README.md
```

## Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd kubernetes-wordpress
   ```

2. **Configure environment variables**:
   Update the `.env` file with your database credentials and other necessary configurations.

3. **Deploy the resources**:
   Apply the Kubernetes manifests using the following command:
   ```bash
   kubectl apply -f manifests/
   ```

4. **Access the WordPress application**:
   Once the resources are deployed, you can access the WordPress application at `http://wordpress.techwithmanny.com`.

## Usage

- The WordPress application will be connected to the MySQL database as defined in the deployment files.
- Ensure that your Kubernetes cluster has access to the default storage class for persistent volume claims.

## Notes

- Make sure to have the necessary permissions to create resources in your Kubernetes cluster.
- Monitor the pods and services to ensure everything is running smoothly:
  ```bash
  kubectl get pods
  kubectl get services
  ```