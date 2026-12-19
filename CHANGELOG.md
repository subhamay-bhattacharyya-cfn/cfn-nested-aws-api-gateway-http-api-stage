## [unreleased]

### ⚙️ Miscellaneous Tasks

- Remove semantic release configuration and related scripts
## [1.3.0] - 2026-10-15

### 🚀 Features

- Add CloudFormation templates and parameters for S3 bucket deployment
- Update CloudFormation templates and parameters for S3 bucket configuration

### 🐛 Bug Fixes

- Restore push and pull_request triggers in CI workflow

### ⚙️ Miscellaneous Tasks

- Update workflows and documentation for improved CI/CD processes
- *(release)* 1.3.0 [skip ci]
## [1.2.1] - 2026-09-15

### 🐛 Bug Fixes

- Update setup-environments workflow to use version 1.3.0

### ⚙️ Miscellaneous Tasks

- Update CODEOWNERS to reflect correct team ownership
- Update CODEOWNERS to correct team handle
- Update CODEOWNERS to correct team reference
- Fix CODEOWNERS formatting for team reference
- Update CODEOWNERS to correct team reference
- Fix CODEOWNERS formatting for team reference
- Correct CODEOWNERS team reference formatting
- Update CODEOWNERS to correct team reference formatting
- Update CODEOWNERS to correct team reference formatting
- Correct CODEOWNERS team reference formatting
- Correct CODEOWNERS team reference formatting
- Update CODEOWNERS to correct team reference formatting
- Fix CODEOWNERS team reference formatting
- Update CODEOWNERS to correct team reference
- Update CODEOWNERS to correct team reference
- Update CODEOWNERS team reference and workflow usage
- Refactor CI workflow and update environment setup to use stable version
- Refactor CI workflow to improve environment configuration output
- Update CI workflow to enhance environment configuration output
- Add environment variables to CI workflow for enhanced configuration
- Refactor CI workflow to streamline environment configuration
- Refactor CI workflow environment variables for clarity
- Refactor CI workflow to extract AWS values dynamically
- Simplify CI workflow by removing AWS value extraction steps
- Update parameters file path in CI workflow for consistency
- Update CI workflow to use dynamic AWS region and correct parameters file path
- Update CI workflow to use vars for AWS region and OIDC role name
- Refactor CI workflow to set up environment variables dynamically
- Update CI workflow to set environment variable and add summary output
- Update CI workflow to use vars for AWS region and account ID in environment setup
- Update OIDC role name in CI workflow summary and output
- Update CI workflow to use nested templates S3 bucket ARN and dynamic AWS account ID
- Update CI workflow to use S3 bucket name for CloudFormation templates
- Refactor CI workflow to use dynamic variables for AWS account ID, OIDC role name, and S3 bucket name
- Update OIDC role name variable in CI workflow and adjust S3 bucket reference
- Update CI workflow to use dynamic environment variable for environment name
- Update CI workflow to use CFN nested templates S3 bucket variable
- Update CI workflow to use specific branch for setup environments
- Update CI workflow to use variable for OIDC role name
- Refactor CI workflow to use environment variable for deployment environment
- Update CI workflow to use outputs from setup-environment for deployment environment
- *(release)* 1.2.1 [skip ci]
## [1.2.0] - 2026-09-14

### 🚀 Features

- Add environments configuration and update .gitignore

### ⚙️ Miscellaneous Tasks

- *(release)* 1.2.0 [skip ci]
## [1.1.0] - 2026-09-14

### 🚀 Features

- Add setup AWS environments workflow

### ⚙️ Miscellaneous Tasks

- *(release)* 1.1.0 [skip ci]
## [1.0.0] - 2026-09-10

### 🚀 Features

- Initialize CloudFormation template repository with semantic release setup
- Update GitHub Actions to use latest checkout action and configure AWS credentials via OIDC
- Remove environment declaration from get-config job in CI workflow
- Update AWS region configuration to use default value if not set
- Refactor CI workflow to use environment variables for AWS configurations and stack names
- Update AWS_ACCOUNT_ID to use vars instead of secrets in CI workflow
- Update OIDC role name handling in CI workflow to use outputs from get-config job
- Simplify CI workflow by removing unused steps and consolidating environment variable handling
- Update get-config job to use environment variables for configuration outputs
- Remove unused environment variables from CI workflow
- Update CI workflow to deploy CloudFormation stack and streamline configuration steps
- Comment out outputs and deploy job in CI workflow for environment configuration
- Add debug output for environment configuration variables in CI workflow
- Update GitHub token requirement in workflow to be optional
- Add workflow_dispatch trigger to CloudFormation deployment workflow and remove unused reusable workflow
- Update CI workflow to use dynamic deployment environment input

### 🐛 Bug Fixes

- Allow dependabot in claude code review workflow
- Allow dependabot bot in claude-code-review workflow
- Skip Claude review when auth secrets are unavailable
- Correct GitHub organization in package.json repository URLs
- Update push paths in CI workflow and add debug output for DEPLOY_ENV
- Correct variable references in CI workflow for AWS_REGION and AWS_ACCOUNT_ID
- Add bug branch to CI workflow triggers
- Remove environment input from workflow dispatch and set default environment to 'ci'
- Clean up environment variable references and remove unused outputs in CI workflow
- Update CI workflow to include environment outputs and deploy step
- Comment out deploy job in CI workflow
- Add CFN_TEMPLATES_S3_BUCKET environment variable and restore deploy job in CI workflow
- Add permissions for actions and id-token in deploy job
- Add read permission for contents in deploy job
- Correct cfn-templates-s3-bucket output reference in CI workflow
- Correct syntax for CFN_TEMPLATES_S3_BUCKET environment variable in CI workflow
- Update parameters-file path in CI workflow
- Update cfn-deploy workflow reference in deploy job
- Update environment from ci to devl in CI workflow
- Add ENVIRONMENT variable to CI workflow
- Update cfn-deploy workflow reference in CI configuration
- Consolidate permissions in CI workflow
- Update job name for S3 bucket deployment in CI workflow
- Comment out job name for S3 bucket deployment
- Rename job from get-config to config and update dependencies in CI workflow
- Update job dependencies in CI workflow to use correct outputs from config
- Rename job from config to get-config and update dependencies in CI workflow
- Add description for CloudFormation S3 Bucket Stack deployment
- Rename job to Get Env Config in CI workflow
- Update cfn-deploy workflow reference to version 1.1.0

### ⚙️ Miscellaneous Tasks

- *(release)* 1.0.0 [skip ci]

### 💼 Other

- *(deps)* Bump actions/checkout from 6 to 7
