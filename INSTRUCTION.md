## vLLM image, fraud detection MCP image and infrastructure-as-code / Terraform

1. Make sure already followed the instruction of **Service Quotas** and **SageMaker Studio**

2. Clone this repository in the JupyterLab instance terminal and all files are now available.
```
git clone https://github.com/budionosanai/google-gemma-eks-vllm-dynamodb-fastmcp-fraud-detection.git
cd google-gemma-eks-vllm-dynamodb-fastmcp-fraud-detection
```

3. Run this shell script in the **scripts** folder to pull and push the vLLM image to ECR private repository.
```
cd scripts
chmod +x vllm-to-ecr.sh
./vllm-to-ecr.sh
```

4. Run this script in the **mcp-server** folder to build and push the MCP server image to the ECR private repository.
```
cd ..

cd mcp-server

aws ecr create-repository \
    --repository-name "mcp-server-gemma-4" \
    --image-scanning-configuration scanOnPush=false \
    --image-tag-mutability MUTABLE \
    --region "us-west-2" 2>/dev/null || echo "Repository already exists, skipping creation."

pip install sagemaker-studio-image-build

sm-docker build . --repository mcp-server-gemma-4:latest
```

5. Run this script to install Terraform. 
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"
brew install gcc
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
terraform --version
```

6. Run this Terraform command in the **terraform** folder to create EKS cluster, DynamoDB table and VPC networking.
```
cd ..
cd terraform
terraform init
terraform plan
terraform apply --auto-approve
```

7. Run this script in the **scripts** folder to generate data and upload it to the "Transactions" DynamoDB table.
```
cd ..
cd scripts
python generate-data.py
```

![DynamoDB data](./images/dynamodb-data.PNG)

##

1. Run this command to install kubectl
```
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.35.3/2026-04-08/bin/linux/amd64/kubectl
chmod +x ./kubectl
mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH
kubectl version --client
```

2. Run this script in the **manifests** folder to update the EKS Auto Mode cluster.
```
cd ..

cd manifests

export AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
  --query Account \
  --output text)

aws eks update-kubeconfig --region us-west-2 --name vllm-mcp-server

export ROLE_NAME=$(aws iam list-roles \
  --query "Roles[?contains(RoleName, 'SageMaker-ExecutionRole')].RoleName" \
  --output text)

aws eks create-access-entry \
  --cluster-name vllm-mcp-server \
  --principal-arn arn:aws:iam::${AWS_ACCOUNT_ID}:role/service-role/${ROLE_NAME} \
  --type STANDARD \
  --region us-west-2

aws eks associate-access-policy \
  --cluster-name vllm-mcp-server \
  --principal-arn arn:aws:iam::${AWS_ACCOUNT_ID}:role/service-role/${ROLE_NAME} \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster \
  --region us-west-2
```

3. Apply this Kubernetes manifest in the **manifests/vllm** folder to deploy the vLLM service.
```
cd vllm
kubectl apply -f ebs.yaml
kubectl apply -f pvc.yaml
kubectl apply -f nodepool.yaml
envsubst < deployment.yaml | kubectl apply -f -
kubectl apply -f service.yaml
```

![vLLM manifest](./images/vllm-manifest.PNG)

4. Run this script in the **manifests/mcp-server** folder to create and configure EKS Pod Identity for access to Amazon DynamoDB.
```
cd ..

cd mcp-server

cat > dynamodb-mcp-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:*"
      ],
      "Resource": "*"
    }
  ]
}
EOF

aws iam create-policy \
    --policy-name DynamoDBMCPPolicy \
    --policy-document file://dynamodb-mcp-policy.json
rm -f dynamodb-mcp-policy.json

cat > trust-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "pods.eks.amazonaws.com"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:TagSession"
      ]
    }
  ]
}
EOF

aws iam create-role \
    --role-name MCPServerPodRole \
    --assume-role-policy-document file://trust-policy.json
rm -f trust-policy.json

aws iam attach-role-policy \
    --role-name MCPServerPodRole \
    --policy-arn arn:aws:iam::${AWS_ACCOUNT_ID}:policy/DynamoDBMCPPolicy

aws eks create-pod-identity-association \
    --cluster-name vllm-mcp-server \
    --namespace default \
    --service-account mcp-server-sa \
    --role-arn arn:aws:iam::${AWS_ACCOUNT_ID}:role/MCPServerPodRole
```

5. Apply this Kubernetes manifest in the **manifests/mcp-server** folder to deploy the MCP server ingress/load balancer.
```
kubectl apply -f serviceaccount.yaml
envsubst < deployment.yaml | kubectl apply -f -
kubectl apply -f service.yaml
kubectl apply -f ingressclassparams.yaml
kubectl apply -f ingressclass.yaml
kubectl apply -f ingress.yaml
```

![MCP server manifest](./images/mcp-server-manifest.PNG)

6. Open Amazon EC2 and navigate to Load Balancers under Load Balancing and wait until the load balancer status changes to Active.

![MCP server ALB](./images/mcp-server-alb.PNG)

7. To access the fraud detection MCP server, you need an MCP-compatible client such as FastMCP or Langchain MCP adapter. Run this command in the **mcp-client** folder to invoke the fraud detection MCP client through load balancer URL.
```
cd ..
cd ..
cd mcp-client
pip install langchain-mcp-adapters
ALB_URL=$(kubectl get ingress mcp-server-gemma -o jsonpath='{.status.loadBalancer.ingress[0].hostname}') python mcp-with-langchain.py
ALB_URL=$(kubectl get ingress mcp-server-gemma -o jsonpath='{.status.loadBalancer.ingress[0].hostname}') python mcp-without-langchain.py
```

![MCP client result](./images/mcp-client-result.PNG)

8. Run this Terraform command in the **terraform** folder to delete all AWS services such as EKS, VPC, DynamoDB and other services.
```
cd ..
cd terraform
terraform destroy --auto-approve
```

9. Run this script to delete the vLLM image and fraud detection MCP server image in the ECR private repositories.
```
aws ecr delete-repository --repository-name mcp-server-gemma-4 --force --region us-west-2
aws ecr delete-repository --repository-name vllm-gemma-4-eks --force --region us-west-2
```

10. Run this script to delete the IAM role and IAM policy.
```
export POLICY_ARN=$(aws iam list-policies \
    --scope Local \
    --query 'Policies[?PolicyName==`DynamoDBMCPPolicy`].Arn' \
    --output text)

aws iam detach-role-policy --role-name MCPServerPodRole --policy-arn "$POLICY_ARN"

aws iam delete-policy --policy-arn "$POLICY_ARN"

aws iam delete-role --role-name MCPServerPodRole
```

11. In SageMaker Studio JupyterLab, click **Stop space** and [delete your SageMaker Studio domain.](https://docs.aws.amazon.com/sagemaker/latest/dg/gs-studio-delete-domain.html#gs-studio-delete-domain-studio)