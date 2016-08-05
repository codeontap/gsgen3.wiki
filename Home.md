gsgen3 is a framework for generating and maintaining AWS CloudFormation (CF) templates to manage the deployment of projects to the AWS cloud. 

It is assumed you understand the capabilities of Cloud Formation - see the [AWS site][cf] for loads of background information.

There are lots of reasons to use Cloudformation, including
* naturally supporting the idea of disposable infrastructure and applying a patterns based approach to infrastructure,
* the ability to declaratively control the use of the majority of AWS services,
* the ability to update stacks, with AWS identifying and managing those resources affected by the update,
* the ability to completely clean up complex infrastructure via removal of a single CF stack, and
* a simple format permitting easy editing, diffing and management using version control tools such as git.

While very powerful, CF templates can quickly become difficult to manage given their 
* verbose, repetitive nature,
* limited facilities for modularisation, and 
* absence of mechanisms to express complex logic. 

For a project of reasonable size, CF templates rapidly become unwieldy if manually maintained. 

Instead of directly manipulating CF templates, gsgen3
* defines the project requirements in a _blueprint_, using a JSON based [DSL][],
* minimises the information to be captured by applying conventions to the use of the CF templates, and
* provides a repeatable mechanism to completely auto-generate CF templates from the blueprint according to these conventions.

Blueprints
* define a conceptual model for expressing the infrastructure requirements of a project, and
* support a hierarchical override mechanism, permitting the selective variation of reusable solution patterns.

The generation mechanism
* assumes a standard directory structure,
* permits the results of one stack to be passed to others, allowing modularisation of CF templates and flexible control of their level of granularity,
* internally uses a JSON aware template engine itself to permit complex logic in defining the contents of CF templates, using the blueprint information as input,
* permits the management of credentials and their injection as required into CF templates, and
* for docker based applications, supports the management of application level configuration information and its injection into docker containers at run-time.

[cf]: https://aws.amazon.com/cloudformation/
[dsl]: https://en.wikipedia.org/wiki/Domain-specific_language