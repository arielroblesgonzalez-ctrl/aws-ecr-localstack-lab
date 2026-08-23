# Amazon ECR Tutorial

## LocalStack Alternative (Optional )

You can use [LocalStack](https://localstack.cloud/) to run the same demonstrations locally without incurring AWS costs. The commands are identical to the AWS CLI after setting up the alias below.

### Quick Setup for Identical Commands
```bash
# Start LocalStack (if not already running)
docker run -d -p 4569:4569 localstack/localstack

# Create alias that makes AWS CLI commands identical to LocalStack
# Easy to revert with: unalias aws
alias aws='awslocal'
```

### Now you can use identical commands:
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin localhost:4569
aws ecr create-repository --repository-name my-repo
aws ecr describe-images --repository-name my-repo
```

### To revert to standard AWS CLI:
```bash
unalias aws
```

---

## Pulling an Image from Amazon ECR

This demonstration shows how to pull an image from your Amazon ECR repository and run it locally.

### Prerequisites
- AWS Account with ECR access
- Docker installed
- AWS CLI configured

### Steps

#### 1. Authenticate
```bash
aws ecr get-login-password --region <Region> | docker login --username AWS --password-stdin <AccountID>.dkr.ecr.<Region>.amazonaws.com
```
*Replace `<Region>` with the AWS Region where your repository is located, and `<AccountID>` with your AWS Account ID number.*

#### 2. Pull the image
```bash
docker pull <AccountID>.dkr.ecr.<Region>.amazonaws.com/<Repository>:latest
```
*Replace `<AccountID>`, `<Region>`, and `<Repository>` with your specific values. The output will confirm that the image was successfully pulled.*

#### 3. Run the container
```bash
docker run -d -p 8080:80 <AccountID>.dkr.ecr.<Region>.amazonaws.com/<Repository>:latest
```
*This runs the container in detached mode and maps port 8080 on localhost to port 80 in the container.*

#### 4. Access the application
Open your web browser and navigate to `http://localhost:8080` to see the NGINX welcome page.

#### 5. Verify container is running
```bash
docker ps
```
*The output lists the running container(s).*

---

## Pushing an Image to Amazon ECR

This demonstration shows how to authenticate, tag, and push a Docker image to Amazon ECR.

### Steps

#### 1. Authenticate
```bash
aws ecr get-login-password --region <Region> | docker login --username AWS --password-stdin <AccountID>.dkr.ecr.<Region>.amazonaws.com
```

#### 2. Pull the image (optional, if not already available)
```bash
docker pull nginx:latest
```

#### 3. Tag the image
```bash
docker tag nginx:latest <AccountID>.dkr.ecr.<Region>.amazonaws.com/<Repository>:latest
```
*Tag the image with your ECR repository path and a tag (e.g., `:latest`).*

#### 4. Push the image
```bash
docker push <AccountID>.dkr.ecr.<Region>.amazonaws.com/<Repository>:latest
```
*This uploads the tagged image to your Amazon ECR repository.*

#### 5. Verify image pushed to repository
- Open the AWS Management Console
- Navigate to the Amazon ECR service
- Select your repository name to confirm the image and tag are visible

---

## Cost Considerations
- AWS Free Tier limitations may apply (e.g., 1GB storage per repository free tier)
- Data transfer costs may apply depending on your location and volume
- Remember to clean up resources to avoid incurring unwanted fees

## Cleanup
### Stop and remove local container:
```bash
docker stop <container-id>
docker rm <container-id>
```

### Remove local image:
```bash
docker rmi <AccountID>.dkr.ecr.<Region>.amazonaws.com/<Repository>:latest
```

### Delete ECR repository:
- Via AWS Management Console: Select repository → Delete
- Via AWS CLI: `aws ecr delete-repository --repository-name <Repository-name> --force`

### Remove Docker login session:
```bash
docker logout <AccountID>.dkr.ecr.<Region>.amazonaws.com
```