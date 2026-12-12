# Deploy, Secure, and Troubleshoot a Model Endpoint in Amazon SageMaker AI

Files for the Pluralsight hands-on lab of the same name.

- `policies/least-privilege-execution-policy.json`: the least-privilege policy for the SageMaker AI execution role. Replace `REPLACE_WITH_MODEL_BUCKET_NAME` with your model bucket name before you paste it into the IAM policy editor.
- `requests/sample-request.json`: the sample transaction that you send to the endpoint from AWS CloudShell.
