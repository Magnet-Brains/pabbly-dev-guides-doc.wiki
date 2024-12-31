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
name: Deploy to AWS EC2

on:
  push:
    branches: [ master, staging ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ github.ref == 'refs/heads/master' && 'production' || 'staging' }}

    steps:
    - uses: actions/checkout@v2

    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v1
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ${{ secrets.AWS_DEFAULT_REGION }}

    - name: Deploy to EC2
      run: |
        aws ssm send-command \
          --instance-ids ${{ github.ref == 'refs/heads/master' && secrets.PROD_EC2_INSTANCE_ID || secrets.STAGING_EC2_INSTANCE_ID }} \
          --document-name "AWS-RunShellScript" \
          --parameters commands=[
            "cd /home/ubuntu/projects/pev-backend-app/${{ github.ref == 'refs/heads/master' && 'production' || 'staging' }}",
            "git pull origin ${{ github.ref_name }}",
            "docker-compose up -d --build"
          ]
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