# Section 3: IAM + EC2
## IAM Basics
* Global
* Users, groups, and roles
* Policies
* DynamoDB-specific - Allowing access only to certain columns: [https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_dynamodb_columns.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_dynamodb_columns.html)
* Diagrams: Page 23

## EC2
* Elastic / Private / Public IPs
* User data
* Instance metadata - http://169.254.169.254/latest/meta-data
* Instance launch types (On demand, reserved, etc) & use cases
* Custom AMIs
* SSH - Private key permissions
* Default credential provider chain: [https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/credentials.html](https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/credentials.html)

## Security groups
* Connection timeouts = security group issue
* Inbound traffic is blocked by default
* Outbound traffic is allowed by default
* Diagrams: Page 33, 35

# Section 4: ELB, ASG, EBS
## ELB
* ALB vs NLB - Supported protocols 
* ALB vs NLB - Visibility of client IP
* Health checks
* HTTPS termination
* Static host name / Dynamic IP
* Session stickiness
* Diagrams: Page 69, 72

## ASG
* EC2 configuration
* Minimum, maximum, and initial capacity
* CloudWatch alarms
* Diagrams: Pages 76, 77

## EBS
* Encryption
* Snapshots
* Diagram: Page 85

# Section 5: Route 53, RDS, ElastiCache, VPC
## Route 53
* DNS: A, AAAA, CNAME, Alias records
* Diagram: Page 94

## RDS & Aurora
* Read replicas
* Multi AZ
* Backups
* Encryption
* Security
* Diagrams: Pages 99, 100

## ElastiCache
* Redis & Memcached
* Write-through vs lazy load
* Diagrams: Pages 106, 107, 111, 112

## VPC
* Public vs private subnets
* Subnets and AZs
* [https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Subnets.html)
* Diagrams: Pages 113, 116

# Section 6: S3
## S3
* Objects - Key, value, max size
* Buckets - Unlimited size, globally unique naming
* Versioning 
* Multipart uploads
* Encryption mechanisms
    * [Server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/dev/serv-side-encryption.html)
    * [Client-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingClientSideEncryption.html)
* Security
* Static website hosting
* Consistency model
    * [S3 data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/dev/Introduction.html#ConsistencyModel)
* CORS
* Performance
* Diagrams: Pages 123, 124, 125, 126

# Section 7: CLI/SDK/IAM Roles and policies
## CLI / SDK:
* Dry runs - Adding --dry-run to CLI call
* Decoding errors with STS
* Instance metadata for EC2 - http://169.254.169.254/latest/meta-data
* Instance credentials: Again, see Default Credential Provider Chain: [https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/credentials.html  ](https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/credentials.html  )

# Section 8: Elastic Beanstalk
## Elastic Beanstalk
* Architectural models
* CloudFormation under the hood
* Deployment models
* Extensions (.ebextensions/*.config)
* Lifecycle policy & S3-based source bundle zips
    * [Managing application versions](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/applications-versions.html)
    * [Version lifecycle](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/applications-lifecycle.html)
* Web vs worker environment (cron.yaml)
* Docker mode - Need a Dockerrun.aws.json file at the root of your zip
    * [Single-container Docker mode](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/single-container-docker-configuration.html)
    * [Multi-container Docker mode](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_docker_v2config.html)
* Diagrams: Page 162, 164-169, 176

