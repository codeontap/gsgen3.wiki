gsgen3 is a framework for generating and maintaining AWS CloudFormation (CF) templates to manage the deployment of projects to the AWS cloud. While very powerful, CF templates can quickly become difficult to manage given their verbose nature, limited facilities for modularisation and absence of mechanisms to express logic. For a project of reasonable size, CF templates rapidly become unwieldy. 

Instead of directly manipulating CF templates, gsgen3
* defines the project requirements in a _blueprint_, using a JSON based [DSL](https://en.wikipedia.org/wiki/Domain-specific_language),
* minimises the information to be captured by applying conventions to the use of the CF templates,
* supports a hierarchical override mechanism in the blueprint, permitting the selective variation of common solution patterns, and
* provides a repeatable mechanism to completely auto-generate the CF template from the blueprint according to these conventions.

It is assumed you understand the capabilities of Cloud Formation - see the [AWS site](https://aws.amazon.com/cloudformation/) for loads of background information.
