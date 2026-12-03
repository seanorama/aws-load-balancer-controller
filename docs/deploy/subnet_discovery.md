# Subnet Auto-Discovery
The AWS Load Balancer Controller (LBC) automatically discovers subnets for creating AWS Network Load Balancers (NLB) and AWS Application Load Balancers (ALB). This auto-discovery process follows three main steps:

1. **Candidate Subnet Determination**: The controller identifies potential candidate subnets
2. **Subnet Filtering**: The controller filters these candidates based on eligibility criteria
3. **Final Selection**: The controller selects one subnet per availability zone

## Candidate Subnet Determination
The controller determines candidate subnets using the following process:

1. **If tag filters are specified**: Only subnets matching these filters become candidates
   
    !!!tip
        You can only specify subnet tag filters for Ingress via IngressClassParams

2. **If no tag filters are specified**:
    * If subnets with matching [role tag](#subnet-role-tag) exists: Only these become candidates
    * [**For LBC version >= 2.12.1**] If no subnets have role tags: Candidates are subnets whose [reachability](#subnet-reachability) (public/private) matches the LoadBalancer's schema


### Subnet Role Tag
Subnets can be tagged appropriately for auto-discovery selection:

* **For internet-facing load balancers**, the controller looks for public subnets with following tags:

    | Key                                     | Value                 |
    | --------------------------------------- | --------------------- |
    | `kubernetes.io/role/elb`                | `1`  or ``            |

* **For internal load balancers**, the controller looks for private subnets with following tags:

    | Key                                     | Value                 |
    | --------------------------------------- | --------------------- |
    |  `kubernetes.io/role/internal-elb`      |  `1`  or ``           |

### Subnet reachability
The controller automatically discovers all subnets in your VPC and determines whether each is a public or private subnet based on its associated route table configuration.
A subnet is classified as public if its route table contains a route to an Internet Gateway.

!!!tip
    You can disable this behavior via SubnetDiscoveryByReachability feature flag.

## Subnet Filtering

1. **IP Address Availability**: Subnets with insufficient available IP addresses(**<8**) are filtered out.

2. **Cluster Tag Check**: The controller checks for cluster tags on subnets. Subnets with ineligible cluster tags will be filtered out.

    | Key                                     | Value                 |
    | --------------------------------------- | --------------------- |
    |  `kubernetes.io/cluster/${cluster-name}`      |  `owned` or `shared`          |

    * If such cluster tag exists but no `<clusterName>` matches the current cluster, those subnets will be filtered out.
    * [**For LBC version < 2.1.1**] subnets without a cluster tag matching cluster name will be filtered out.

    !!! tip
        You can disable this behavior via the `SubnetsClusterTagCheck` feature flag. When disabled, no cluster tag check will be performed against subnets.

    !!! tip
        You can use [`--default-subnets`](#default-subnets-overrides-cluster-name-tag-discovery) to bypass cluster tag discovery entirely. See below.

## Default Subnets defined from configuration, not tag discovery**

You can specify subnet IDs for load balancer placement using the [`--default-subnets`](configurations.md) controller flag. When set, the controller uses these subnets instead of discovering subnets via `kubernetes.io/cluster/<cluster-name>` tags.

```
--default-subnets=subnet-abc123,subnet-def456,subnet-ghi789
```

Benefits of this approach:

- Enables unlimited quantity of clusters to share the same subnet (assuming IP availability). While with the named tagging approach, the quantity is limited by the AWS limit of "50 user-defined tags".
- It also avoids the need to remove tags from subnets when clusters are destroyed.
- Self-contained control of the cluster configs and no interference with existing resources. It is bad practice for infrastructure management tooling to modify existing resources which are managed by other systems.

With `--default-subnets`:

* The controller fetches the specified subnets and filters them by [role tag](#subnet-role-tag) (`kubernetes.io/role/elb` or `kubernetes.io/role/internal-elb`) to determine which subnets serve internet-facing vs internal load balancers
* If no role tags are found, the [reachability fallback](#subnet-reachability) applies (when enabled)
* The `kubernetes.io/cluster/<cluster-name>` tag is **not required** on subnets
* [IP address availability](#subnet-filtering) filtering still applies
* Per-resource subnet annotations (e.g., `alb.ingress.kubernetes.io/subnets`) still override this setting

## Final Selection

The controller selects one subnet per availability zone. When multiple subnets exist per Availability Zone, the following priority order applies:

1. Subnets with cluster tag for the current cluster (`kubernetes.io/cluster/<clusterName>`) are prioritized
2. Subnets with lower lexicographical order of subnet ID are prioritized

## Minimum Subnet Requirements

* **ALBs**: Require at least two subnets across different Availability Zones by default

    !!! tip
        For customers allowlisted by the AWS Elastic Load Balancing team, you can enable the [ALBSingleSubnet feature gate](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/configurations/#feature-gates). This allows provisioning an ALB with just one subnet instead of the standard requirement of two subnets.