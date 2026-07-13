# Checkmk Deployment

Deploys Checkmk (Raw Edition) for internal infrastructure monitoring.

## Deployment
1. Prepare the deployment directory:
   ```bash
   sudo mkdir -p /opt/checkmk
   sudo chown $USER:$USER /opt/checkmk
   cd /opt/checkmk

   git clone git@github.com:sdrwtf-labs/checkmk-deployment.git .
   ```
2. Configure the environment variables:
   ```bash
   cp .env.example .env
   nano .env
   ```
3. Start the service:
   ```bash
   docker compose up -d
   ```

## Continuous Deployment
Changes pushed to the `main` branch are automatically deployed via GitHub Actions. Requires the SSH private key secret in the repository settings.
