# AWS CLI Commands – Basics

## Setup

- Check the AWS CLI version:

```bash
aws --version
```

- Configure the CLI, then try a few basic commands. `my-bucket` and `myfile.txt` are placeholders, not a real bucket:

```bash
aws configure
aws s3 ls
aws s3 cp myfile.txt s3://my-bucket/
aws ec2 describe-instances --region us-east-1
```

`aws configure` prompts for an access key and a secret key. Those values stay in the local AWS CLI credential file. They do not belong in this repository.

---

Folded in from [d-rich-cloud/cloud-support-labs](https://github.com/d-rich-cloud/cloud-support-labs) (`notes/was-cli-commandsd.md`). The original note was an incomplete fragment; the commands above are the ones it contained, with the code fence closed so the page renders.
