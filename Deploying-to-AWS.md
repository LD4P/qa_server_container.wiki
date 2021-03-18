## Overview

We provide templates that help with the process of deploying this container to Amazon Web Services (AWS).  

## Required Background Knowledge

There is an expectation that you have general knowledge of AWS services and an AWS account.  Some of the services you will need to be familiar with and set up in advance are:

* [VPC](https://aws.amazon.com/vpc/?vpc-blogs.sort-by=item.additionalFields.createdDate&vpc-blogs.sort-order=desc) (Virtual Private Cloud) - defines public subnet that provides outside access to the application; also defines private subnet that provides access to each major component including configurations for things like firewall settings within a security group and ports
* [ECS](https://aws.amazon.com/ecs) (Elastic Container Service) - the application running as a Docker container will be deployed to ECS, on an EC2 cluster within your VPC
* [S3 file storage](https://aws.amazon.com/s3/) (Simple Storage Service) - environment variable configurations are stored in S3 
* [EFS](https://aws.amazon.com/efs/) (Elastic File System) - the database and authority configurations are each stored in EFS which allows them to have mountable drives providing Docker volumes; these will be setup through the templates
* [CloudFormation](https://aws.amazon.com/cloudformation/) - processes templates and provisions the ECS, S3, and EFS resources based on the configurations in the templates
