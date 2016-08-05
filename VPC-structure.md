gsgen3 currently assumes a full B class is assigned to each VPC. This is split into 16 CIDRs, each of which associated with a tier in the solution. Each CIDR is then further divided into subnet CIDRs one for each Availability Zone (AZ) in the region. The availability zones required for a project can be selected from those available, with zone "a" and "b" being used by default.

NAT servers can optionally be configured, with a further choice being whether there will be a NAT server per AZ. Based on these choices, the necessary route tables are automatically created.

gsgen3 creates a security group (where supported) for each component in the solution and does not currently make use of NACLs for traffic control. As a result, all subnets are configured with an open NACL .

gsgen3 supports a fixed set of slices for segments - s3, eip, vpc, dns and key.

s3 generates a logs and backup bucket specific to the segment, and assigns them expiration policies. The logs bucket is typically used to capture vpc specific logs, can provide a long term archive of all logs related to the vpc, and can be the source for log forwarding to logging infrastructure shared across an account. The backup bucket is largely intended for capturing database backups. Either bucket can also be used for other purposes as defined by the project/application, in which case a specific prefix should be used to clearly identify the data as project specific.

eip defines elastic IP addresses for any NAT servers, which are then passed via cloud_init to the NAT servers when they are created. Allocation of a fixed IP is important when log data is being forwarded to a shared logging server, as it permits the use of IP based IAM security policies.

vpc defines the vpc, internet gateway, subnets, nacls, route tables and nat servers required by the segment configuration. It expects the s3 and eip slices to have alreayd been created.

dns defines a private route53 domain for the segment, permitting the use of private dns entries within the vpc. An example is where a statsd end point needs to be known within the vpc, but may change as the supporting container may move from one ECS server to the next.

key defines a KMS Customer Key for the segment. This key is assumed by the manageCrypto script and is used to protect any credentials associated with the segment.
