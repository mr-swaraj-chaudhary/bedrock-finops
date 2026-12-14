# Bedrock FinOps

A pair of AWS and Python scripts for:

- Discovering or creating tagged Amazon Bedrock application inference profiles.
- Invoking a Claude chat model and an embedding model through those profiles.
- Reporting AWS Cost Explorer data for the tagged inference profiles.

The scripts use the AWS SDK for Python (Boto3) and do not require a new AWS application or server to run.

## Prerequisites

- Python 3.9 or later
- An AWS account
- An AWS IAM identity (user or role) with access to the required AWS APIs
- Access to the configured Bedrock models in `us-west-2`
- AWS Cost Explorer enabled for the account
- AWS credentials that can be used by Boto3

## 1. Clone the project

```bash
git clone <repository-url>
cd bedrock-finops
```

Replace `<repository-url>` with the URL of this repository.

## 2. Create a virtual environment

macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

## 3. Install dependencies

The scripts require Boto3:

```bash
python -m pip install --upgrade pip
python -m pip install boto3
```

AWS CLI is optional for setup and credential management, but is useful for testing the environment:

```bash
aws configure
```

## 4. Configure AWS credentials

Boto3 can use credentials configured by AWS CLI, environment variables, an IAM role, or another standard AWS credentials provider.

For a local development machine:

```bash
aws configure
```

Enter the AWS access key ID, secret access key, default region, and output format when prompted. The scripts explicitly use `us-west-2` for Bedrock, while Cost Explorer is an account-level service.

You can also use environment variables:

```bash
export AWS_ACCESS_KEY_ID="<access-key-id>"
export AWS_SECRET_ACCESS_KEY="<secret-access-key>"
export AWS_SESSION_TOKEN="<session-token>"  # Only for temporary credentials
export AWS_DEFAULT_REGION="us-west-2"
```

On AWS (EC2, ECS, or Lambda), attach an appropriate IAM role to the compute resource instead of storing credentials in the project.

## 5. Enable the Bedrock models

In the AWS Console, open **Amazon Bedrock > Model access** and request access to:

- `anthropic.claude-3-5-sonnet-20241022-v2:0`
- `amazon.titan-embed-text-v2:0`

Model availability and access approval can vary by AWS Region and account.

## 6. Create the required IAM permissions

The identity running `main.py` needs permissions to discover foundation models and application inference profiles, create inference profiles, read profile tags, and invoke the models. For example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockProfileAndModelAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock:ListFoundationModels",
        "bedrock:ListInferenceProfiles",
        "bedrock:CreateInferenceProfile",
        "bedrock:ListTagsForResource",
        "bedrock:InvokeModel"
      ],
      "Resource": "*"
    }
  ]
}
```

The identity running `cost-trackage.py` also needs Cost Explorer access:

```json
{
  "Version": "2012-10-17",
  "Effect": "Allow",
  "Statement": [
    {
      "Sid": "CostExplorerReadAccess",
      "Effect": "Allow",
      "Action": "ce:GetCostAndUsage",
      "Resource": "*"
    }
  ]
}
```

For a production deployment, scope these permissions to the specific AWS account, Region, resources, and tags allowed by your environment.

## 7. Activate cost-allocation tags

Activate the following Bedrock application inference profile tags in **AWS Billing and Cost Management > Cost Allocation Tags**:

- `teracloud:account`
- `teracloud:component:type`

Tag activation and cost reporting may take up to 24 hours to appear in Cost Explorer. Activating tags from AWS IAM or the AWS CLI is not shown in the scripts; they must be enabled in Billing and Cost Management before cost data can be grouped by them.

## 8. Review the project constants

Both scripts contain sample tenant and model values. Update them if they do not match your AWS environment:

| Setting | Location | Default |
|---|---|---|
| AWS Region | `main.py` | `us-west-2` |
| Chat model | `main.py` | Claude 3.5 Sonnet v2 |
| Embedding model | `main.py` | Titan Embed Text v2 |
| Account tag value | Both scripts | `acc-41` |
| Chat tag value | Both scripts | `acc-41-claude-3.5` |
| Embedding tag value | Both scripts | `acc-41-embed-2.0` |

The account and model tag names are also defined at the top of both scripts. Keep the values consistent when modifying the configuration.

## 9. Run the scripts

### Create profiles and invoke the models

```bash
python main.py
```

This script:

1. Lists available foundation models.
2. Finds or creates an application inference profile for the chat model.
3. Finds or creates an application inference profile for the embedding model.
4. Applies the configured account and model tags.
5. Sends the sample chat prompts and embedding text to Bedrock.

If a matching tagged inference profile exists, the script reuses it.

### Report tagged Bedrock costs

```bash
python cost-trackage.py
```

The cost script reads the previous 30 days of AWS Cost Explorer data and prints:

- Chat model costs
- Embedding model costs
- Account-level costs
- Daily input, output, and total costs when data is available

Costs are shown in US dollars and may be delayed or not yet available for newly activated tags.

## Troubleshooting

### `NoCredentialsError`

Confirm that credentials are configured:

```bash
aws sts get-caller-identity
```

If this command fails, configure credentials or attach a valid IAM role.

### `AccessDeniedException`

Confirm that the IAM identity has the Bedrock and Cost Explorer permissions listed above. Also verify that the requested models are enabled for the account.

### `Model use case details` or model access errors

Request model access in the Bedrock console for the configured Region and account.

### Profile not found

Verify that a Bedrock foundation model ARN was returned for each configured model ID. Availability differs by Region and may require newer model IDs.

### No cost data returned

Confirm that:

- Cost Explorer is enabled.
- `teracloud:account` and `teracloud:component:type` are activated as cost-allocation tags.
- Usage occurred after the tags were created.
- The script's tag values match the profile tags.

## Cleanup

The profile deletion section in `main.py` is currently commented out. To avoid ongoing AWS usage or charges, delete inference profiles you no longer need from **Amazon Bedrock > Inference profiles** or with the AWS CLI.

The sample model invocations and Bedrock usage are billable, and Cost Explorer can also take time to process usage.
