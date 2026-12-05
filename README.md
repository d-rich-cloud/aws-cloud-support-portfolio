# AWS Cloud Support Portfolio

Hi, I'm Dave (David W. Rich). I'm a career changer studying toward AWS cloud support and toward cloud security and governance, risk, and compliance (GRC).

This repository is the single home for that work: study notes, hands-on labs, troubleshooting runbooks, and small support tools. Notes and labs that started in three other public repositories are folded in here. Each source is listed under [Sources](#sources).

## Technical focus

- **Cloud:** AWS (EC2, S3, IAM, VPC, CloudWatch)
- **Security and GRC:** IAM least privilege, credential hygiene, and the cloud security and governance topics in my current coursework. I am studying for CompTIA Security+. I have not earned that certification.
- **Operating systems:** Linux (Ubuntu / Amazon Linux) and the macOS command line
- **Tools:** AWS CLI, Bash, Python, Markdown

I do not hold an AWS certification yet. AWS Cloud Practitioner is a study goal, not a completed certification.

## Repository structure

- [runbooks/](runbooks/) — Step-by-step troubleshooting guides for common AWS issues.
- [labs/](labs/) — Hands-on AWS lab notes, including the CLI and IAM bootstrap.
- [notes/](notes/) — Study notes and cheat sheets for AWS, the command line, JSON, and Python.
- [coursera/](coursera/) — Notes from the Cloud Technology Consultant Professional Certificate.
- [support-tools/](support-tools/) — Small scripts for support-style tasks, including [check_logs.py](support-tools/check_logs.py).

## Current goals

- [ ] Complete the AWS Cloud Practitioner certification (not yet earned)
- [ ] Continue studying for CompTIA Security+ (not yet earned)
- [ ] Master Linux command-line basics
- [ ] Build a basic automated backup script using the AWS CLI

## Current training

I am enrolled in the **Cloud Technology Consultant Professional Certificate** on Coursera, a multi-course program covering:

- Core cloud concepts and architectures
- Infrastructure as a Service (IaaS) and Platform as a Service (PaaS)
- Cloud security and governance fundamentals
- Working with cloud environments (with an emphasis on AWS-style services)
- Client requirements, communication, and documentation

This repository includes my notes, lab summaries, and troubleshooting-style documentation from that program. Course 1 (Introduction to AWS Cloud Careers) is complete. Course 2 (Introduction to Information Technology and AWS Cloud) is in progress. I have not finished the program.

### Coursera artifacts in this repo

- [coursera/progress.md](coursera/progress.md) — Overall certificate progress and reflections
- [coursera/aws-cloud-careers-overview.md](coursera/aws-cloud-careers-overview.md) — How I understand AWS career paths and where I fit
- [coursera/course-1-notes.md](coursera/course-1-notes.md) — Cloud fundamentals from the first course
- [coursera/course-2-intro-it-and-aws-notes.md](coursera/course-2-intro-it-and-aws-notes.md) — Support-focused notes from "Introduction to Information Technology and AWS Cloud"
- [coursera/aws-core-services-overview.md](coursera/aws-core-services-overview.md) — Support-focused notes on EC2, S3, IAM, and CloudWatch
- [coursera/cloud-technology-consultant-overview.md](coursera/cloud-technology-consultant-overview.md) — How this program maps to cloud support work

## Sources

These public repositories were read in order to fold useful notes into this one. They were not modified.

- [d-rich-cloud/aws-cloud-learning](https://github.com/d-rich-cloud/aws-cloud-learning) — A learning-focus README only (AWS fundamentals, Linux, the CLI, and incident-style troubleshooting). That repository had no other files. The same focus is how this portfolio is organized: [notes/](notes/), [runbooks/](runbooks/), and [labs/](labs/).
- [d-rich-cloud/cloud-support-labs](https://github.com/d-rich-cloud/cloud-support-labs) — Cheat sheets, now under [notes/](notes/):
  - [notes/json-as-guide.md](notes/json-as-guide.md) (source: `notes/json-as-guide.md`)
  - [notes/python-aws-support.md](notes/python-aws-support.md) (source: `notes/python-aws-support.md`)
  - [notes/aws-cli-commands.md](notes/aws-cli-commands.md) (source: `notes/was-cli-commandsd.md`; the original snippet was incomplete, and the commands are unchanged)
  - [notes/zsh-macos-notes.md](notes/zsh-macos-notes.md) (source: `notes/zsh-macos-notes.md`)
- [d-rich-cloud/was-cli-iam-boostrap](https://github.com/d-rich-cloud/was-cli-iam-boostrap) — IAM and CLI bootstrap write-up, now in [labs/aws-cli-iam-bootstrap/](labs/aws-cli-iam-bootstrap/). The folder name corrects the source repository's spelling. The lesson about rotating access keys after an accidental exposure is kept. This copy has no access key, secret key, or account ID.

## License

Released under the [MIT License](LICENSE). Copyright David W. Rich.
