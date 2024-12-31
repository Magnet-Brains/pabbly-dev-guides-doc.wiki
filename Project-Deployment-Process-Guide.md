I'll provide a comprehensive guide for deploying your MERN stack application using GitHub Actions and EC2. I'll organize this into clear sections and include all necessary configurations.

1. EC2 Instance Setup
```bash
# Launch Ubuntu EC2 instance
- Launch latest Ubuntu Server LTS
- Instance type: t2.micro (or as per your requirement)
- Configure VPC and Security Group
  - Allow ports: 22 (SSH), 80 (HTTP), 443 (HTTPS)
  - Keep MongoDB port 27017 internal only

# Create and associate Elastic IP
- Navigate to EC2 > Elastic IPs
- Allocate new Elastic IP
- Associate with your EC2 instance
```

2. Initial Server Configuration
```bash
# SSH into your instance
ssh -i your-key.pem ubuntu@your-elastic-ip

# Update system
sudo apt update && sudo apt upgrade -y

# Create required directories
sudo mkdir -p /home/ubuntu/projects/pev-backend-app/{production,staging}
sudo mkdir -p /var/www/html/pev-backend-app/{production,staging}
sudo mkdir -p /home/ubuntu/deploy
sudo mkdir -p /var/lib/mongodb
sudo mkdir -p /var/log/mongodb

# Set proper permissions
sudo chown -R ubuntu:ubuntu /home/ubuntu/projects
sudo chown -R ubuntu:ubuntu /var/www/html/pev-backend-app
sudo chown -R ubuntu:ubuntu /home/ubuntu/deploy
sudo chown -R ubuntu:ubuntu /var/lib/mongodb
sudo chown -R ubuntu:ubuntu /var/log/mongodb
```

3. Install Required Software
```bash
# Install Docker
sudo apt install docker.io docker-compose -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ubuntu

# Install Nginx
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

4. Configure Nginx
```bash
# Create Nginx configuration
sudo nano /etc/nginx/conf.d/production.yourdomain.conf
```

```nginx
# Production configuration
server {
    listen 80;
    server_name production.yourdomain.com;
    root /var/www/html/pev-frontend-app/production;
    index index.html;

    # Security headers
    server_tokens off;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Cache-Control "no-store";

    # Deny access to sensitive files and directories
    location ~ /vendor/ {
        deny all;
        return 404;
    }

    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    location ~* /.+\.(markdown|md|twig|yaml|yml|ini)$ {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    location ~* (Gruntfile|package|bower|gulpfile)\.(js|json|jsonc)$ {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    location ~* composer\. {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    # Frontend routing
    location / {
        try_files $uri $uri/ /?$args;
    }

    # Backend API proxy
    location /api/ {
        proxy_pass http://localhost:5000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header Forwarded $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Original-Request $request_uri;
        proxy_set_header Referer $http_referer;
    }
}

# Staging configuration
server {
    listen 80;
    server_name staging.yourdomain.com;
    root /var/www/html/pev-frontend-app/staging;
    index index.html;

    # Security headers
    server_tokens off;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Cache-Control "no-store";

    # Deny access to sensitive files and directories
    location ~ /vendor/ {
        deny all;
        return 404;
    }

    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    location ~* /.+\.(markdown|md|twig|yaml|yml|ini)$ {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    location ~* (Gruntfile|package|bower|gulpfile)\.(js|json|jsonc)$ {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    location ~* composer\. {
        deny all;
        access_log off;
        log_not_found off;
        return 404;
    }

    # Frontend routing
    location / {
        try_files $uri $uri/ /?$args;
    }

    # Backend API proxy
    location /api/ {
        proxy_pass http://localhost:4000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header Forwarded $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Original-Request $request_uri;
        proxy_set_header Referer $http_referer;
    }
}
```

Additional SSL Setup Steps:
```bash
# Install Certbot
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Obtain SSL certificates for both domains
sudo certbot --nginx -d production.yourdomain.com
sudo certbot --nginx -d staging.yourdomain.com

# Verify Nginx configuration
sudo nginx -t
sudo systemctl restart nginx

# Set up auto-renewal
sudo systemctl status certbot.timer
```

5. Create MongoDB Configuration
```bash
# Create MongoDB config file
sudo nano /home/ubuntu/deploy/mongod.conf
```

```yaml
storage:
  dbPath: /data/db
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
net:
  bindIp: 0.0.0.0
  port: 27017
#security:
#  authorization: enabled
```

6. GitHub Repository Setup
- Create new repository
- Enable branch protection rules:
  - Go to Settings > Branches > Add rule
  - Protect master and staging branches
  - Require pull request reviews (2 reviewers)
  - Enable "Automatically delete head branches"

7. Create IAM User and Policies
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:RebootInstances",
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ssm:SendCommand",
                "ssm:GetCommandInvocation"
            ],
            "Resource": [
                "arn:aws:ec2:region:account-id:instance/your-instance-id",
                "arn:aws:ssm:region:account-id:document/*"
            ]
        }
    ]
}
```

8. Create GitHub Actions Workflow
```yaml
# .github/workflows/awsdeploy.yml
name: Deployment
on:
  push:
    branches:
      - master
      - staging

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: awsdeploy

    steps:
    - name: Checkout Code
      uses: actions/checkout@v3
    
    - name: 🛠️ Determine Deployment Configuration
      id: deployment-config
      env:
        REPO_NAME: ${{ github.event.repository.name }}
        GITHUB_BRANCH: ${{ github.ref_name }}
      run: |
        # Determine application type
        case "$REPO_NAME" in 
          *"frontend-app")
            echo "APP_TYPE=frontend" >> $GITHUB_OUTPUT
            echo "✨ Detected Frontend Application"
            ;;
          *"backend-app")
            echo "APP_TYPE=backend" >> $GITHUB_OUTPUT
            echo "🖥️ Detected Backend Application"
            ;;
          *)
            echo "❌ Unable to determine application type from repository name"
            exit 1
            ;;
        esac

        # Determine deployment target based on branch
        case "$GITHUB_BRANCH" in
          "master")
            echo "TARGET_ENV=production" >> $GITHUB_OUTPUT
            echo "TARGET_DIRECTORY=/home/ubuntu/projects/${{ github.event.repository.name }}/production" >> $GITHUB_OUTPUT
            echo "WEBROOT_DIRECTORY=/var/www/html/${{ github.event.repository.name }}/production" >> $GITHUB_OUTPUT
            echo "TARGET_INSTANCE=${{ secrets.PROD_EC2_INSTANCE_ID }}" >> $GITHUB_OUTPUT
            echo "CONTAINER_NAME=${{ github.event.repository.name }}-production" >> $GITHUB_OUTPUT
            echo "🚀 Deployment Target: Production"
            ;;
          "staging")
            echo "TARGET_ENV=staging" >> $GITHUB_OUTPUT
            echo "TARGET_DIRECTORY=/home/ubuntu/projects/${{ github.event.repository.name }}/staging" >> $GITHUB_OUTPUT
            echo "WEBROOT_DIRECTORY=/var/www/html/${{ github.event.repository.name }}/staging" >> $GITHUB_OUTPUT
            echo "TARGET_INSTANCE=${{ secrets.STAGING_EC2_INSTANCE_ID || secrets.PROD_EC2_INSTANCE_ID }}" >> $GITHUB_OUTPUT
            echo "CONTAINER_NAME=${{ github.event.repository.name }}-staging" >> $GITHUB_OUTPUT
            echo "🧪 Deployment Target: Staging"
            ;;
          *)
            echo "❌ Unsupported branch: $GITHUB_BRANCH"
            exit 1
            ;;
        esac
    
    - name: Configure AWS CLI
      run: |
        aws configure set aws_access_key_id ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws configure set aws_secret_access_key ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws configure set default.region ${{ secrets.AWS_DEFAULT_REGION }}
    
    - name: Clone Repository to Server
      env:
        TARGET_DIRECTORY: ${{ steps.deployment-config.outputs.TARGET_DIRECTORY }}
        TARGET_INSTANCE: ${{ steps.deployment-config.outputs.TARGET_INSTANCE }}
      run: |
        # Execute AWS SSM command and capture output and error
        aws ssm send-command \
          --targets "Key=instanceIds,Values=$TARGET_INSTANCE" \
          --document-name "AWS-RunShellScript" \
          --comment "Cloning/Updating Repository" \
          --parameters '{
            "commands":[
              "if [ ! -d '$TARGET_DIRECTORY' ]; then",
              "  sudo -u ubuntu mkdir -p '$TARGET_DIRECTORY'",
              "fi",
              "cd '$TARGET_DIRECTORY'",
              "if [ ! -d .git ]; then",
              "  sudo -u ubuntu git init",
              "  sudo -u ubuntu git remote add origin https://${{ secrets.TOKEN_GITHUB }}@github.com/${{ github.repository }}.git",
              "  sudo -u ubuntu git fetch origin",
              "  sudo -u ubuntu git checkout -b '$GITHUB_REF_NAME' --track origin/'$GITHUB_REF_NAME'",
              "else",
              "  sudo -u ubuntu git reset --hard origin/'$GITHUB_REF_NAME'",
              "  sudo -u ubuntu git pull https://${{ secrets.TOKEN_GITHUB }}@github.com/${{ github.repository }}.git '$GITHUB_REF_NAME'",
              "fi"
            ]
          }' \
          --output text
    
    - name: Build and Deploy Frontend
      if: steps.deployment-config.outputs.APP_TYPE == 'frontend'
      env:
        TARGET_DIRECTORY: ${{ steps.deployment-config.outputs.TARGET_DIRECTORY }}
        WEBROOT_DIRECTORY: ${{ steps.deployment-config.outputs.WEBROOT_DIRECTORY }}
        TARGET_INSTANCE: ${{ steps.deployment-config.outputs.TARGET_INSTANCE }}
        TARGET_ENV: ${{ steps.deployment-config.outputs.TARGET_ENV }}
      run: |
        # Execute AWS SSM command and capture output and error
        aws ssm send-command \
          --targets "Key=instanceIds,Values=$TARGET_INSTANCE" \
          --document-name "AWS-RunShellScript" \
          --comment "Building Frontend for $TARGET_ENV" \
          --parameters '{
            "commands":[
              "# Ensure project directory exists",
              "sudo mkdir -p '$TARGET_DIRECTORY'",
              
              "# Ensure webroot directory exists with correct permissions",
              "sudo mkdir -p '$WEBROOT_DIRECTORY'",
              "sudo chown -R ubuntu:ubuntu '$WEBROOT_DIRECTORY'",
              
              "# Change to project directory",
              "cd '$TARGET_DIRECTORY'",
              
              "# Install dependencies and build",
              "npm ci",
              "npm run build", 
              
              "# Copy built files to webroot",
              "sudo rsync -avur --delete '$TARGET_DIRECTORY/dist/' '$WEBROOT_DIRECTORY'",
              
              "# Ensure correct permissions",
              "sudo chown -R www-data:www-data '$WEBROOT_DIRECTORY'"
            ]
          }' \
          --output text

    - name: Deploy Backend
      if: steps.deployment-config.outputs.APP_TYPE == 'backend'
      env:
        TARGET_DIRECTORY: ${{ steps.deployment-config.outputs.TARGET_DIRECTORY }}
        TARGET_INSTANCE: ${{ steps.deployment-config.outputs.TARGET_INSTANCE }}
        CONTAINER_NAME: ${{ steps.deployment-config.outputs.CONTAINER_NAME }}
      run: |
        # Execute AWS SSM command and capture output and error
        aws ssm send-command \
          --targets "Key=instanceIds,Values=$TARGET_INSTANCE" \
          --document-name "AWS-RunShellScript" \
          --comment "Deploying Backend to $CONTAINER_NAME" \
          --parameters '{
            "commands":[
              "# Change to project directory",
              "cd '$TARGET_DIRECTORY'",
              
              "# Install dependencies",
              "npm ci",
              
              "# Restart Docker container",
              "sudo docker container restart '$CONTAINER_NAME'"
            ]
          }' \
          --output text
```

9. Set up GitHub Secrets
Navigate to repository Settings > Environments > New environment
Create two environments: production and staging
Add these secrets to each:
- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- AWS_DEFAULT_REGION
- PROD_EC2_INSTANCE_ID (for production)
- STAGING_EC2_INSTANCE_ID (for staging)
- TOKEN_GITHUB

10. Deploy the Application
- Push code to either master or staging branch
- GitHub Actions will automatically:
  - Pull latest code
  - Build Docker containers
  - Deploy to appropriate environment

11. Monitor Deployment
- Check GitHub Actions tab for deployment status
- Monitor AWS Systems Manager > Run Command > Command history
- Check container logs:
```bash
docker-compose logs -f
```

12. Final Verification
```bash
# Check running containers
docker ps

# Verify Nginx configuration
sudo nginx -t
sudo systemctl status nginx

# Test API endpoints
curl http://localhost:5000/api/health  # Production
curl http://localhost:4000/api/health  # Staging
```

Would you like me to explain any particular part in more detail or help with specific configurations?