# AWS private S3 access – cloud networking case study

**Focus:** Cloud engineering, routing, private connectivity and least-privilege access  
**Status:** Learning-project documentation based on the described AWS VPC exercise. The original Terraform files, deployment logs and AWS account evidence are not included. This page is not a claim of live infrastructure or a successful new deployment.

## Goal

Design private access from an EC2 workload to an S3 bucket without giving the instance a public IP address or requiring an internet gateway route from the private subnet.

## Architecture

```mermaid
flowchart LR
  subgraph VPC[AWS VPC]
    direction TB
    P[Public subnet]
    subgraph PRIVATE[Private subnet]
      EC2[EC2 instance without public IP]
      SG[Security group]
      EC2 --- SG
    end
    RT[Private route table]
    VPCE[S3 gateway VPC endpoint]
    EC2 --> RT
    RT --> VPCE
  end
  ROLE[IAM role: scoped S3 access] -. instance profile .-> EC2
  VPCE --> S3[(Private S3 bucket)]
```

The gateway endpoint adds a route for the regional S3 prefix list to the associated route table. The destination bucket's policy and the workload's IAM policy must both allow the intended operations as appropriate. The endpoint does not grant permission by itself.

## Network and access design

| Component | Example design decision | Reason |
| --- | --- | --- |
| VPC | Dedicated private address space (example: 10.0.0.0/16) | Network isolation and clear segmentation |
| Public subnet | Example 10.0.1.0/24 | Separate any intentionally internet-facing resources |
| Private subnet | Example 10.0.2.0/24; public IP assignment disabled | Workload does not need public exposure |
| Route table | Separate association for the private subnet | Keep private traffic paths explicit |
| S3 gateway endpoint | Associate with private route table | Provide a route to S3 without NAT for this access path |
| IAM role | Only required bucket/object actions | Least privilege; no access key stored in source code |
| Security group | No inbound access unless specifically required | Reduce unnecessary connectivity |
| S3 bucket | Block public access; limit access to the intended workload | Avoid accidental data exposure |

## Proposed infrastructure workflow

1. Define network, subnets and route-table associations in Terraform.
2. Define the S3 gateway endpoint and associate it with the private route table.
3. Define the workload IAM role and least-privilege policy for a test bucket.
4. Configure the private EC2 instance to use the role and avoid public IP assignment.
5. Review the infrastructure plan, verify cost and permissions, and only deploy in a separately authorized sandbox.

## Proposed validation checklist

| Test | Expected result | Evidence to collect |
| --- | --- | --- |
| Private subnet association | Instance is in the intended subnet | Subnet details or infrastructure output |
| Public exposure | No public IP and no unnecessary inbound access | Instance and security group details |
| S3 route | Private route table contains S3 endpoint route | Route-table output |
| Allowed access | Workload can list or read only permitted test objects, as specified | CLI response using synthetic test objects |
| Denied access | Workload cannot access an unrelated bucket or forbidden object | AccessDenied result |
| Repeatable infrastructure | Terraform plan describes the intended resources and no unintended public exposure | Reviewed plan output |
| Cleanup | Remove test infrastructure and verify no resources left running | Resource inventory / destroy review |

All items above are proposed checks until validated against the original files or a fresh, authorized lab. Do not claim they passed based on this document.

## Operational and cost considerations

- Use dummy test objects rather than customer or personal data.
- Do not commit credentials, tokens, Terraform state or secret-bearing variables.
- Verify IAM and bucket permissions independently of network reachability.
- EC2, data transfer, S3 usage, and other resources can incur charges. Review any plan and account budget before approval; this document creates no resources.

## Learning outcomes

The exercise brings together subnet segmentation, route-table associations, private service access, IAM, and infrastructure-as-code planning. These concepts apply to entry-level cloud support, cloud engineering and DevOps roles.

**Next evidence to add:** the actual Terraform configuration, a redacted plan, screenshots showing route associations, and a sanitized access validation log. The related [Node.js CI/CD demo](https://github.com/DINO-XO/nodejs-demo-app) provides existing source-code evidence for deployment automation.
