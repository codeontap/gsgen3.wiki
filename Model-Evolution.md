A powerful feature of Cloud Formation is the ability to update an existing stack. The process makes only those changes necessary to change the existing infrastructure to reflect that defined by the updated template.

This feature permits blueprints to evolve as new features are added to AWS and exposed through CloudFormation. A new feature can be added in the freemarker templates, the templates for affected slices to be regenerated and the deployed infrastructure to be updated without the necessity for the complete application to be stopped and recreated.

Similarly, regular changes such as AMI updates can use the same approach to permit regular maintenance of security patches via update of AMI references.

In the case of ECS, CloudFormation provides mechanisms for containers to be updated with zero downtime in the case of multi-AZ deployments. This provides an elegant model for updating application versions without affecting availability.
