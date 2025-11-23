# ambient-it-s3-lab

A hands-on lab repository for experimenting with Amazon S3 and related AWS features. This project contains exercises, example configurations, and scripts to help learn S3 fundamentals, security best practices, and practical integrations.

## Goals
- Learn core S3 concepts (buckets, objects, versioning, lifecycle rules).
- Practice secure access patterns (IAM roles, bucket policies, presigned URLs).
- Explore S3 integrations (static website hosting, event notifications, Lambda triggers).

## Prerequisites
- AWS account with sufficient permissions to create S3 buckets, IAM roles/policies, and Lambda (for advanced exercises).
- AWS CLI configured (aws configure).
- Optional: Terraform or CloudFormation if you prefer IaC automation.

## Repository structure
- docs/         — Lab guides and architecture diagrams
- examples/     — Example scripts, CLI commands, Terraform snippets
- scripts/      — Utility scripts for setup/teardown
- README.md     — This file

## Quick start (manual)
1. Create an S3 bucket:
   ```bash
   aws s3 mb s3://my-ambientit-lab-bucket --region us-east-1
   ```
2. Enable versioning:
   ```bash
   aws s3api put-bucket-versioning --bucket my-ambientit-lab-bucket --versioning-configuration Status=Enabled
   ```
3. Upload a file:
   ```bash
   aws s3 cp ./examples/sample.txt s3://my-ambientit-lab-bucket/sample.txt
   ```

## Example: generate a presigned URL (Python)
```python
import boto3

s3 = boto3.client('s3')
url = s3.generate_presigned_url(
    ClientMethod='get_object',
    Params={'Bucket': 'my-ambientit-lab-bucket', 'Key': 'sample.txt'},
    ExpiresIn=3600
)
print(url)
```

## Exercises
1. Create a bucket with server-side encryption (SSE-S3).
2. Create a bucket policy that allows read-only access to a specific IAM role.
3. Configure an event notification to trigger a Lambda function on object creation.

## Cleanup
- Remove objects and delete the bucket:
  ```bash
  aws s3 rm s3://my-ambientit-lab-bucket --recursive
  aws s3 rb s3://my-ambientit-lab-bucket
  ```

## Contributing
Contributions, improvements, and new lab exercises are welcome. Please open issues and PRs.

## License
MIT
