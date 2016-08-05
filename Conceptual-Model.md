gsgen3 uses a collection of JSON files to model various aspects of projects and applications, in order to maximise its reuse. 

At the top level is the organisation, representing the entity which owns a collection of projects. Each project is deployed to one or more environments.

A blueprint captures the definition of the infrastructure required for each environment.  At the lowest level, the infrastructure exists within one or more segments (physically implemented as a vpc). Normally there will be one segment per environment, but segments permit the possibility of an environment that spans multiple regions or the partitioning of the environment across multiple segments to permit enhanced levels of isolation between parts of the environment. The solution describes the components present in the segment, which are distributed across a number if tiers.

Where the application as packaged via docker containers, the solution contains details of the containers that make up the services and tasks to be created in ECS.

The application level is specific to docker based architectures, and defines the environment variables that should be passed to each container. gsgen3 provides a small set of generic containers and corresponding deployment configurations, which are supplemented by those specific to the project.
