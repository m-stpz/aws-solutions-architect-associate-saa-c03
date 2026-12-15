# CloudFormation

- Declarative way of outlining AWS infra, for any resource
- For example, you say, I want:
  - 1 security group
  - 2 EC2 instances using this SG
  - 1 S3 bucket
  - ELB in front of these machines
- Then, CloudFormation creates these, in the right order and with the correct config

- Infrastructure as code [IaC]
  - no resources are manually created, great for control
  - changes to infra are reviewed through code

- cost
  - each resource in the stack is tagged, so you can see how much a stack costs you
  - estimate costs for resources using cloudformation template
  - saving strategy: in dev, you could automate deletion of resources at 5pm and recreate at 8am

- productivty
  - ability to destroy and re-create infra on the fly
  - automated generation of diagrams
    - infrastructure composer
  - declarative programming

## Hands on

1. CloudFormation / stacks / create stack

```yml
Resources:
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      AvailabilityZone: us-east-1a
      ImageId: ami-a4c7db2
      InstaceType: t2.micro
```

2. Upload template file
3. View in application composer
4. Stack name
5. Add tag
