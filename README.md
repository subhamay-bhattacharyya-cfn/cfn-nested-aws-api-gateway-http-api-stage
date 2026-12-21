# CloudFormation Nested Stack Template : API Gateway HTTP API Stage

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-stage/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/bda4174ddc9a3aac41d4e2a662375df9/raw/cfn-nested-aws-api-gateway-http-api-stage.json)](https://gist.github.com/subhamay-bhattacharyya/bda4174ddc9a3aac41d4e2a662375df9)

---

This repository contains a nested CloudFormation template that creates an API Gateway **HTTP API stage**. It can either create a stage on an existing HTTP API or, in CI, create a throwaway HTTP API and stage for pipeline testing.

## Overview

This is a **nested stack template** designed to be invoked from a parent/root CloudFormation stack. The template is stored in this repository and should be uploaded to an S3 bucket for reference by parent stacks.

## Template Files

### CloudFormation Templates

- **`cloudformation/template.yaml`** — Nested template that creates an HTTP API stage (auto-deploy enabled)

### Config Files

- **`cloudformation/parameters.json`** — Parameter values for the development environment
- **`cloudformation/stack-config.json`** — Stack name, template path and parameter file path

## Template Features

- ✅ HTTP API stage with `AutoDeploy` enabled, so route changes are published automatically
- ✅ Normal mode: creates a stage on an existing HTTP API (`HttpApiId`)
- ✅ CI mode: creates its own HTTP API and stage when `CiSuffix` is set
- ✅ Tags (`ProjectName`, `Environment`) on the API and stage

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | `cfn-nested` | Project name used in resource tags (lowercase letters, numbers, hyphens; max 20 chars) |
| `Environment` | String | `devl` | Deployment environment used in resource tags |
| `CiSuffix` | String | `""` | Optional CI suffix. When set, the stack creates its own HTTP API. Leave empty for a normal deployment |
| `HttpApiId` | String | `""` | ID of the existing HTTP API to create the stage on. Required when `CiSuffix` is empty; ignored when `CiSuffix` is set |
| `StageName` | String | `prod` | Name of the stage to create (letters, numbers, hyphens, underscores; max 128 chars) |

## Outputs

- `HttpApiId` — ID of the HTTP API the stage belongs to
- `StageName` — Name of the API Gateway stage
- `InvokeUrl` — Invoke URL in the form `https://<api-id>.execute-api.<region>.amazonaws.com/<stage>`

## Resources Created

| Mode | Condition | Resources |
| ----- | ----------- | ----------- |
| CI | `CiSuffix` is set | `AWS::ApiGatewayV2::Api` (`CiHttpApi`, HTTP protocol), `AWS::ApiGatewayV2::Stage` (`CiHttpApiStage`) |
| Normal | `CiSuffix` is empty | `AWS::ApiGatewayV2::Stage` (`HttpApiStage`) on the API given by `HttpApiId` |

## Usage

### 1. Upload the Template to S3

```bash
aws s3 cp cloudformation/template.yaml s3://your-cfn-bucket/templates/template.yaml
```

### 2. Reference from Parent Stack

In your parent/root CloudFormation template:

```yaml
HttpApiStageNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/templates/template.yaml
    Parameters:
      ProjectName: !Ref ProjectName
      Environment: !Ref Environment
      CiSuffix: !Ref CiSuffix
      HttpApiId: !Ref HttpApiId
      StageName: prod
    Tags:
      - Key: Environment
        Value: !Ref Environment

Outputs:
  InvokeUrl:
    Value: !GetAtt HttpApiStageNestedStack.Outputs.InvokeUrl
```

### 3. Deploy Using AWS CLI

#### Option A: Stage on an Existing HTTP API

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-http-api-stage-dev \
  --parameter-overrides \
    ProjectName=cfn-nested \
    Environment=devl \
    HttpApiId=abc123def4 \
    StageName=prod
```

#### Option B: CI Mode (creates its own HTTP API)

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-http-api-stage-ci \
  --parameter-overrides \
    ProjectName=cfn-nested \
    Environment=devl \
    CiSuffix=$CI_PIPELINE_ID \
    StageName=prod
```

> **Note:** `cloudformation/parameters.json` is a flat key/value map. The AWS CLI's `--parameters` option expects `ParameterKey`/`ParameterValue` pairs, so pass values with `--parameter-overrides` as shown above.

## Invoke URL

The stage is reachable at the `InvokeUrl` output. Note that HTTP APIs return `404` until at least one route is defined on the API. CI mode creates no routes, so its stage returns `404` for every request.

## Best Practices Implemented

- ✅ Auto-deploy stages, so there is no separate deployment step to manage
- ✅ Optional CI mode for unique, self-contained test APIs
- ✅ Tags for project and environment on every created resource
- ✅ Outputs returned to the parent stack via `Outputs` (no `Export` entries)

## License

MIT
