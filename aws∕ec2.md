# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_ec2" {
  source = "git::https://github.com/shubhamkohale0007/terraform-module-ec2-version.git?ref=aws/ec2/v1.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_instance.ec2_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance) | resource |
| [aws_security_group.ec2_sg](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_ami.ubuntu](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_instance_type"></a> [instance\_type](#input\_instance\_type) | n/a | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_instance_id"></a> [instance\_id](#output\_instance\_id) | n/a |
| <a name="output_security_group"></a> [security\_group](#output\_security\_group) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2026-12-15)

- :twisted_rightwards_arrows:**[PR #4](https://github.com/shubhamkohale0007/terraform-module-ec2-version/pull/4)** - terraform ec2 changes

<!-- techpivot/terraform-module-releaser:release-pr:1:shubhamkohale0007/terraform-module-ec2-version#4 -->

## `v1.0.0` (2026-12-15)

- :twisted_rightwards_arrows:**[PR #3](https://github.com/shubhamkohale0007/terraform-module-ec2-version/pull/3)** - terraform sg name modified

<!-- techpivot/terraform-module-releaser:release-pr:1:shubhamkohale0007/terraform-module-ec2-version#3 -->