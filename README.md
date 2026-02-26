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
          ECR_REPOSITORY: my-ecr-name
          TAGS: |
            latest
            ${{ github.sha }}
          TEST_COMMAND: docker run --rm "$IMAGE" npm test
```

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `AWS_ROLE_ARN` | yes | Role the workflow assumes via OIDC |
| `AWS_REGION` | yes | Region of the ECR repo |
| `AWS_ACCOUNT_ID` | yes | AWS account number |
| `ECR_REPOSITORY` | yes | ECR repository name, without host or tag |
| `TAGS` | no (default `latest`) | Tags to apply, separated by newlines or commas |
| `TEST_COMMAND` | no | Command run against the built image before pushing |
| `CONTEXT` | no (default `.`) | Docker build context |
| `DOCKERFILE` | no (default `./Dockerfile`) | Dockerfile path |

## Testing before push

The image is built and loaded into the local Docker daemon first. If `TEST_COMMAND` is set it is then run with
`bash -e`, and the image is only pushed if it succeeds. Inside the command:

* `$IMAGE` is the first tag, fully qualified (e.g. `<host>/my-ecr-name:latest`)
* `$IMAGE_TAGS` lists every fully qualified tag, one per line

## Changelog

### v2
* **Breaking:** `TAG` replaced by `ECR_REPOSITORY` and `TAGS` (multiple tags supported)
* Added optional `TEST_COMMAND`, run before the image is pushed

### v1
* Initial action version
