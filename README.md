
 # AI AWS Security Guard

 Automated S3 security scanning (Python + boto3) with an **AI-assisted remediation workflow** powered by a **custom AWS MCP** connection.

Credits to NextWork for the learning material and images used in this project.
- [Build an AI Security Guard for AWS](https://learn.nextwork.org/projects/ai-aws-security-guard)


 ## Architecture flow

 ![Architecture flow diagram](docs/architecture-flow-diagram.png)

 ## Scan + fix loop

 ![Scan and fix workflow](docs/scan-and-fix.png)

 ## Prerequisites

 - Python 3.12+ 
 - Tools: `pip` and `uv`
 - Python Virtual Environment Setup
 - AWS Account Setup and CLI Installation

 ## Setup

- Ensure all prerequisites are installed
``` bash
python --version
pip --version
uv --version
aws --version
```

 - Create and activate the virtual environment
```bash
 python -m venv venv
 source venv/bin/activate
```

 - Ensure `boto3` is installed
```bash
uv pip install boto3
```

 ## How to Run
```bash
python scanner.py
```
 You’ll see:

 - how many buckets were found
 - warnings/critical messages for buckets that are not fully protected
 - a final summary with how many issues were detected

 The function `scan_s3_buckets()` also returns a list of findings (dictionaries with `bucket`, `issue`, and `severity`).

 ---

 ## AI-assisted remediation (AWS MCP workflow)

 The NextWork project flow is:

 1. Run `scanner.py` to generate findings.
 2. Ask your AI assistant to remediate (e.g. “fix all critical S3 issues”).
 3. The assistant uses **AWS MCP** tools to:
    - translate the request into safe AWS operations
    - execute the operations against your account
 4. Re-run `scanner.py` to verify the fixes.

 A common remediation for buckets missing Public Access Block is enabling all four protections.

 Example AWS CLI action (conceptual):

 - `aws s3api put-public-access-block --bucket <BUCKET> --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true`

 ---

 ## Custom AWS MCP used in this project

 This project was operated with a custom **AWS MCP server** connection, so the assistant can execute AWS operations during chat.

 In this environment, the AWS MCP integration exposes (at least) these tools:

 - **`mcp0_call_aws`**
   - Executes an AWS CLI command.
   - Notes/constraints (important):
     - Command must start with `aws` and be valid AWS CLI syntax.
     - No shell pipes (`|`), redirects (`>`), substitutions (`$()`), or other shell operators.
     - Region defaults to `sa-east-1` unless you pass `--region`.
 - **`mcp0_suggest_aws_commands`**
   - Suggests AWS CLI commands from natural language (useful when you’re not sure what command you need yet).

 ### Why MCP matters here

 The scanner detects issues, but it does not automatically remediate them.
 The remediation loop happens through MCP:

 - You provide intent in natural language.
 - The assistant chooses the correct AWS API/CLI operation.
 - The MCP tool executes the command with your configured AWS credentials.
 - You verify by re-running `scanner.py`.

 ---

 ## Troubleshooting

 - **`NoSuchPublicAccessBlockConfiguration`**
   - This means the bucket has no Public Access Block configuration and will be flagged as `CRITICAL`.
 - **`AccessDenied` / permission errors**
   - Confirm your IAM principal has permissions for `s3:GetPublicAccessBlock` and (if fixing) `s3:PutPublicAccessBlock`.
 - **Unexpected region behavior**
   - S3 is global, but some tooling defaults a region; be explicit with `--region` when using AWS CLI/MCP if needed.

 ---



