# AWS CLI and IAM Bootstrap

## Overview

This note documents the secure initialization of an AWS learning environment, focusing on Identity and Access Management (IAM) and Command Line Interface (CLI) integration.

## Security principles applied

- **Least privilege:** Created a dedicated `Dave-Admin` IAM user for daily operations.
- **Root protection:** Root account secured with MFA and stored for emergency use only.
- **Credential hygiene:** Access keys were rotated after an accidental exposure. That was handled as a security incident.

## Lesson learned

Access keys were exposed by accident. The lesson is the response, not the key values.

- Daily CLI use goes through a dedicated IAM user, not the root user.
- The root user stays protected with MFA and is reserved for emergencies.
- A leaked access key is rotated. The key value is not copied into a repository, a ticket, or a note.
- The AWS account ID is not recorded here either.

The source write-up does not include the exposed key or an account ID. This copy does not add them.

## Implementation steps

The source note records the start of an AWS CLI v2 install and stops there. Later setup steps were not in the source, so they are not invented here.

1. **AWS CLI v2 installation:**

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

---

Folded in from [d-rich-cloud/was-cli-iam-boostrap](https://github.com/d-rich-cloud/was-cli-iam-boostrap). This folder is named `aws-cli-iam-bootstrap` to correct that repository's spelling. The source README ended inside the install code block; the fence is closed here and no further commands were added.
