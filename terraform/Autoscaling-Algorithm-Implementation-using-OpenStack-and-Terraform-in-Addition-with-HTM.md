This section is intended to show how to implement an algorithm for autosaling resources in OpenStack using Terraform and HTM. Consider all the steps outlined. The test was done on an OpenStack based on MicroStack Canonical distribution, Terraform version is `0.14.10` and HTM is in version `2.1.15`. The deployment was performed in a machine named _Deployment Machine_ with the following hardware requirements:

| Feature           | Value             |
|-------------------|-------------------|
| CPU               | 2                 |
| RAM               | 4 GiB             |
| Disk              | 50 GB             |
| OS Used           | Ubuntu 20.04 LTS  |

The basic connection architecture between components is presented in the next figure:

![Terraform and OpenStack and HTM connection](uploads/scenario_architecture.png)

The contents of this page are:

# Introduction


# Procedure to Replicate Experimentation


## Autoscaling Algorithm Implemented with Python


# Expected Results
