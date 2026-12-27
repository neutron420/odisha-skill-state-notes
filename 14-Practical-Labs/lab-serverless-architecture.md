# Practical 7: Complete Serverless Architecture (`API Gateway -> Lambda -> DynamoDB -> CloudWatch`)

> **End-to-End Serverless Implementation**: Building a zero-server REST API (`POST /items` & `GET /items/{id}`) using **Amazon API Gateway** (tagged, throttled, X-Ray active tracing), **AWS Lambda** (least-privilege execution role, optionally VPC-bound with Gateway Endpoints), **Amazon DynamoDB** (SSE encrypted, Deletion Protection, PITR, On-Demand, tagged), and **CloudWatch Logs & X-Ray**.

---

## 1. Architecture Diagram

```mermaid
flowchart LR
    Client["Client / Curl / Web App"] -->|"HTTPS POST / GET"| WAF["AWS WAF Web ACL (Optional Protection)"]
    WAF --> APIGW["Amazon API Gateway (REST Proxy + Usage Plan + X-Ray)"]
    APIGW -->|"Invoke (Resource Policy)"| Lambda["AWS Lambda (Python 3.12 + Execution Role)"]
    Lambda -->|"PutItem / GetItem (HTTPS)"| DDB["Amazon DynamoDB (Encrypted + Deletion Protection + PITR)"]
    Lambda -.->|"Logs & Traces"| CW["CloudWatch Logs + AWS X-Ray"]
    APIGW -.->|"Execution Logs & Traces"| CW
```

---

## 2. Step-by-Step Implementation (Console + CLI)

### Step 1: Create DynamoDB Table (Encrypted, Deletion Protection, PITR, Tagged)
```bash
export AWS_REGION="us-east-1"

aws dynamodb create-table \
  --table-name ServerlessItems \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --sse-specification Enabled=true \
  --deletion-protection-enabled \
  --tags Key=env,Value=competition Key=owner,Value=odisha \
  --region $AWS_REGION

aws dynamodb wait table-exists --table-name ServerlessItems --region $AWS_REGION
aws dynamodb update-continuous-backups --table-name ServerlessItems \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true --region $AWS_REGION
```

### Step 2: Create IAM Execution Role for Lambda
```bash
cat > lambda-trust.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]
}
EOF
aws iam create-role --role-name ServerlessApiLambdaRole --assume-role-policy-document file://lambda-trust.json
aws iam attach-role-policy --role-name ServerlessApiLambdaRole --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam attach-role-policy --role-name ServerlessApiLambdaRole --policy-arn arn:aws:iam::aws:policy/AWSXRayDaemonWriteAccess

# Least-privilege DynamoDB policy scoped ONLY to ServerlessItems
ACCOUNT_ID=$(aws sts get-caller-identity --query 'Account' --output text)
cat > lambda-ddb-policy.json << EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["dynamodb:PutItem", "dynamodb:GetItem", "dynamodb:UpdateItem", "dynamodb:Query"],
      "Resource": "arn:aws:dynamodb:${AWS_REGION}:${ACCOUNT_ID}:table/ServerlessItems"
    }
  ]
}
EOF
aws iam put-role-policy --role-name ServerlessApiLambdaRole --policy-name DynamoDBAccess --policy-document file://lambda-ddb-policy.json
```

### Step 3: Write & Deploy Lambda Function (`lambda_function.py`)
```python
import json, os, boto3

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ["TABLE_NAME"])

def lambda_handler(event, context):
    method = event.get("httpMethod", "")
    path_params = event.get("pathParameters") or {}
    if method == "POST":
        body = json.loads(event.get("body") or "{}")
        item_id = body.get("id")
        if not item_id:
            return {"statusCode": 400, "body": json.dumps({"error": "id is required"})}
        table.put_item(Item={"id": str(item_id), "payload": body.get("payload", "")})
        return {"statusCode": 201, "body": json.dumps({"status": "saved", "id": item_id})}
    elif method == "GET" and "id" in path_params:
        resp = table.get_item(Key={"id": path_params["id"]})
        item = resp.get("Item")
        if not item:
            return {"statusCode": 404, "body": json.dumps({"error": "not found"})}
        return {"statusCode": 200, "body": json.dumps(item)}
    return {"statusCode": 405, "body": json.dumps({"error": "method not allowed"})}
```

Package and deploy:
```bash
zip function.zip lambda_function.py
ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/ServerlessApiLambdaRole"

LAMBDA_ARN=$(aws lambda create-function \
  --function-name ServerlessItemsHandler \
  --runtime python3.12 \
  --role $ROLE_ARN \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --environment Variables="{TABLE_NAME=ServerlessItems}" \
  --tracing-config Mode=Active \
  --tags env=competition,owner=odisha \
  --region $AWS_REGION --query 'FunctionArn' --output text)
```
*(If VPC-bound per **WSC2024 Day 1**: add `--vpc-config SubnetIds=$PRIV_SUB_A,$PRIV_SUB_B,SecurityGroupIds=$LAMBDA_SG`, attach `AWSLambdaVPCAccessExecutionRole`, AND ensure the subnet Route Table has a **DynamoDB Gateway Endpoint**!)*

### Step 4: Create API Gateway REST API, Proxy Integration, Resource Permission, & Stage
```bash
API_ID=$(aws apigateway create-rest-api --name ServerlessItemsAPI \
  --endpoint-configuration types=REGIONAL \
  --tags env=competition --region $AWS_REGION --query 'id' --output text)

ROOT_ID=$(aws apigateway get-resources --rest-api-id $API_ID --region $AWS_REGION --query 'items[0].id' --output text)
ITEMS_RES=$(aws apigateway create-resource --rest-api-id $API_ID --parent-id $ROOT_ID --path-part items --region $AWS_REGION --query 'id' --output text)
ITEM_ID_RES=$(aws apigateway create-resource --rest-api-id $API_ID --parent-id $ITEMS_RES --path-part "{id}" --region $AWS_REGION --query 'id' --output text)

# Wire POST /items and GET /items/{id} with AWS_PROXY integration
for pair in "$ITEMS_RES:POST" "$ITEM_ID_RES:GET"; do
  RES_ID=${pair%%:*}
  METHOD=${pair##*:}
  aws apigateway put-method --rest-api-id $API_ID --resource-id $RES_ID --http-method $METHOD --authorization-type NONE --region $AWS_REGION
  aws apigateway put-integration --rest-api-id $API_ID --resource-id $RES_ID --http-method $METHOD \
    --type AWS_PROXY --integration-http-method POST \
    --uri "arn:aws:apigateway:${AWS_REGION}:lambda:path/2015-03-31/functions/${LAMBDA_ARN}/invocations" \
    --region $AWS_REGION
done

# Grant API Gateway permission to invoke Lambda (CRITICAL! Console auto-adds this; CLI does NOT!)
aws lambda add-permission \
  --function-name ServerlessItemsHandler \
  --statement-id apigateway-invoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:${AWS_REGION}:${ACCOUNT_ID}:${API_ID}/*/*" \
  --region $AWS_REGION

# Deploy stage 'prod' with Active X-Ray Tracing and Throttling
aws apigateway create-deployment --rest-api-id $API_ID --stage-name prod --region $AWS_REGION
aws apigateway update-stage --rest-api-id $API_ID --stage-name prod --region $AWS_REGION \
  --patch-operations op=replace,path=/tracingEnabled,value=true op=replace,path='/*/*/throttling/rateLimit',value=100 op=replace,path='/*/*/throttling/burstLimit',value=200
```

---

## 3. Testing, Logs & Troubleshooting
```bash
BASE_URL="https://${API_ID}.execute-api.${AWS_REGION}.amazonaws.com/prod"
curl -s -X POST "${BASE_URL}/items" -H "Content-Type: application/json" -d '{"id":"101","payload":"test-ok"}'
curl -s "${BASE_URL}/items/101"
aws logs tail /aws/lambda/ServerlessItemsHandler --follow --region $AWS_REGION
```

| Error | Root Cause | Fix |
|---|---|---|
| **`500 Internal Server Error`** (`Invalid permissions on Lambda function`) | Created API integration via CLI/IaC without calling `aws lambda add-permission` | Run `aws lambda add-permission` with `apigateway.amazonaws.com` and exact `source-arn` |
| **`502 Bad Gateway`** (`Malformed Lambda proxy response`) | With `AWS_PROXY`, Lambda MUST return dict with `statusCode` (int), `body` (JSON string, NOT raw dict!) | Ensure `return {"statusCode": 200, "body": json.dumps(...)}` |
| **`Task timed out`** when Lambda is in VPC | Lambda in VPC has no NAT Gateway and no DynamoDB Gateway Endpoint | Attach **DynamoDB Gateway Endpoint** to Lambda subnet's Route Table |
| **`ProvisionedThroughputExceededException`** / Hot Partitions | Uneven partition key distribution (`District M2 B03` / `State M1 S1-03`) | Redesign partition key for high cardinality + use On-Demand (`PAY_PER_REQUEST`) + batch writes |
