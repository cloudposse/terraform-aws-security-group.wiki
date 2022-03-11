## Deprecating Inputs

We want to migrate to a consistent set of name across modules. However, it is also quite painful to be forced to rename, so where possible we would like to maintain existing names but mark them deprecated and feed them into the new names. We do this by putting deprecated variables into a `variables-deprecated.tf` file and then in the file where the new variable is defined (usually `variables.tf`, but for variables from this module, usually `security-group-variables.tf`) following each new variable declaration with a `locals` block that merges the deprecated variable with the new variable into a local with the same name as the new variable. We put the `locals` definition here because we need to keep it even after we delete the `variables-deprecated.tf` file, and we need to keep it updated if the new variable definition changes or when the old variable is deleted.

## Naming Conventions

We now use these names with these meanings:

#### associated_security_group_ids

`associated_security_group_ids` is a list of IDs of Security Group that are "associated" (AWS' term) with the resource being created. In other words, the new resource is placed in or becomes a member of the Security Groups identified by the IDs. 

Most often our modules got this information as `existing_security_groups` and a boolean `use_existing_security_groups`, and the recent change was to call this input simply `security_groups`. However, there is no consistency in naming in the AWS provider (redshift_cluster calls it `cluster_security_groups`, elasticache_replication_group calls it `security_group_ids`, ec2_instance calls it just `security_groups` but accepts legacy security group names as well as IDs) and in our modules we typically have several lists of security groups (see below), so just calling this `security_groups` is very confusing. 

Using "associated" makes it clear the purpose, and suffixing with "ids" makes it clear the type. Since AWS in inconsistent and variously uses ARNs, IDs, and Names to identify resources, including the type is helpful.

#### allowed_security_group_ids

`allowed_security_group_ids` are security groups that are allowed ingress to the resource being created. Typically rules allowing this are added to the single created security group, as it should be unnecessary to modify an existing security group, but where desired, these rules can be added to the first in the list of "associated" security groups.

#### allow_all_egress

AWS by default creates security groups that allow no ingress but allow all egress. When Terraform starts managing rules for the security group, it removes this default egress rule. Modules should include an `allow_all_egress` boolean to restore that rule when `true`, and it should default to `true` unless there is some compelling reason for it not to. 

#### security_group_description

Our modules have evolved over time (at community request) to provide more useful descriptions of Security Groups. Unfortunately, Terraform cannot change the description of an existing security group; instead it must replace the SG with a new one with the new description. For this reason, changes to the description field, while beneficial for new users, can be too disruptive on existing infrastructure to be worth it. In order to provide users with control over the description and thus mitigate the impact of changes, all modules that create security groups should include a `security_group_description` input which, if set, overrides any other kind of generated or default description. 

### Instance Metadata Services

Although not actually part of the Security Group module, since we are covering consistent naming of inputs, we document here that we are using the following inputs and defaults to configure the AWS Instance Metadata Service. Note that our inputs do not exactly match the Terraform resource inputs because we have chosen to use boolean inputs rather than string inputs to toggle features. Our standard `metadata_options` block looks like this
```
  metadata_options {
    http_endpoint               = (var.metadata_http_endpoint_enabled) ? "enabled" : "disabled"
    http_put_response_hop_limit = var.metadata_http_put_response_hop_limit
    http_tokens                 = (var.metadata_http_tokens_required) ? "required" : "optional"
  }
```
and defaults are

```
metadata_http_endpoint_enabled = true
metadata_http_put_response_hop_limit = 2
metadata_http_tokens_required = true
```
We picked these defaults so that we default to best security practices with a concession (hop limit 2 instead of 1) to running containerized services. However, `metadata_http_tokens_required = true` may break some existing applications and is a breaking change, so when implemented, it should be noted in the release notes, along with how to preserve the previous settings. 

## Optional Inputs

This module (`terraform-aws-security-group`) is among the first to implement the new Cloud Posse standard for optional inputs in Terraform. Because of issues like [this](https://github.com/cloudposse/terraform-aws-eks-node-group/issues/67) (just one of many, many examples) we are going to follow [Hashicorp's advice](https://github.com/hashicorp/terraform/issues/26755#issuecomment-719103775) and prohibit the conditional creation of resources based on values of inputs. If you want to condition the creation of a resource (e.g. `count = xxx ? 1 : 0`) based on whether the input is supplied or not, the way we are going to do it is to make the optional input a list. A supplied value will be in a list with 1 element. An omitted value will use the default list of 0 elements. It will remain standard practice to depend on the _value_ of `enabled`, but otherwise we should avoid conditional creation of resources based on input values until advised otherwise by Hashicorp.

Unfortunately, this also means we cannot use `for_each` when the values might be generated during apply. This appears to be a consequence of the fact that `for_each` requires a `set` and the cardinality of the set depends on the values generated (adding 2 of the same value to a set only increases the size of the set by 1). So we can only use `for_each` when we can guarantee the values are all known an plan time, which is generally only when they are hard coded by the use as, for example, rule names. Otherwise use `count`.


## References

Issues with Terraform management of Security Group Rules: drift detection, cyclical dependencies, and competing for control: a [post from a Hashicorp engineer](https://github.com/hashicorp/terraform-provider-aws/pull/9032#issuecomment-639545250)

Bug in Terraform AWS provider requires multiple `apply` cycles to update `aws_elasticache_replication_group` security groups:
- https://github.com/hashicorp/terraform-provider-aws/issues/20139
- https://github.com/cloudposse/terraform-aws-elasticache-redis/issues/121

Some problems with the previous version:
- https://github.com/cloudposse/terraform-aws-elasticache-redis/issues/122
- https://github.com/cloudposse/terraform-aws-elasticache-redis/issues/123
- https://github.com/cloudposse/terraform-aws-elasticache-redis/pull/119#issuecomment-866221257
- https://github.com/cloudposse/terraform-aws-elasticache-redis/issues/123


