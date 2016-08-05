gsgen3 is a framework for generating and maintaining AWS CloudFormation (CF) templates to manage the deployment of projects to the AWS cloud. While very powerful, CF templates can quickly become difficult to manage given their verbose nature and limited facilities for modularisation.

gsgen3 takes a somewhat opinionated approach to minimise the amount of information needed to be provided in order for complete templates to be produced, as well as providing mechanisms for the output of one template to be consumed by another. It also supports the hierarchical override of configuration, again allowing selective variation of common patterns.

It is assumed you understand the capabilities of Cloud Formation - see the [AWS site](https://aws.amazon.com/cloudformation/) for loads of background information.
