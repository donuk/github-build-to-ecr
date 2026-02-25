# Build ECR Image Github Action

This is a github action which can be used to automatically deploy from github to ECR.

## Usage

A minimal workflow using this action would look something like this:

```
---
name: Build to ECR
on:
  push:
    branches: ["develop"]

permissions:
  id-token: write
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build docker container to ECR
        uses: donuk/github-build-to-ecr@v1
        with:
          AWS_ROLE_ARN: arn:aws:iam::xxx:role/my-aws-role
          AWS_REGION: xxx
          AWS_ACCOUNT_ID: xxx
          AWS_TAG: my-ecr-name:latest
```

## Changelog

### v1
* Initial action version
