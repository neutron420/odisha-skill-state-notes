# Troubleshooting: Amazon API Gateway Integration Failure (`500`, `502`, `403`, CORS)

- **Symptom**: API Gateway requests return `500 Internal Server Error`, `502 Bad Gateway`, `403 Missing Authentication Token`, or browser CORS errors.
- **Diagnosis**: Enable API Gateway CloudWatch Execution Logs (`INFO`/`ERROR` with full request/response data) and AWS X-Ray active tracing, or test directly with `aws apigateway test-invoke-method`.
- **Diagnostic Commands**:
  ```bash
  aws apigateway get-rest-apis --region us-east-1
  aws apigateway test-invoke-method --rest-api-id <API_ID> --resource-id <RES_ID> --http-method POST --region us-east-1
  aws lambda get-policy --function-name <LAMBDA_NAME> --region us-east-1
  ```
- **Root Causes & Fixes**:
  1. **`500 Internal Server Error` (`Invalid permissions on Lambda function`)**: CLI/IaC wired integration without adding Lambda resource-based permission -> run `aws lambda add-permission --principal apigateway.amazonaws.com --action lambda:InvokeFunction --source-arn "arn:aws:execute-api:us-east-1:<ACCT>:<API_ID>/*/*"`.
  2. **`502 Bad Gateway` (`Malformed Lambda proxy response`)**: With `AWS_PROXY`, Lambda returned raw string or `body` as a Python dict instead of JSON string -> always return `{"statusCode": 200, "headers": {"Content-Type": "application/json"}, "body": json.dumps(...)}`.
  3. **`403 Missing Authentication Token`**: Wrong resource path (`/post_data` vs `/post_data/`), wrong HTTP method (`GET` vs `POST`), OR forgot `aws apigateway create-deployment --stage-name prod` after editing routes!
  4. **CORS Error in Browser**: Missing `OPTIONS` mock/preflight method OR Lambda proxy response lacks `"Access-Control-Allow-Origin": "*"` header.
- **Verification**: `curl -i https://<API_ID>.execute-api.us-east-1.amazonaws.com/prod/<PATH>` returns `200`/`201` with expected JSON payload.
