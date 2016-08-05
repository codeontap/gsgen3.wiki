The gsgen3 directory tree is designed to permit flexibility in the choice of which environments get deployed to which accounts, and how this information is version controlled.

It assumes a specific aws account is being targetted by deployments, and so the root of the tree is named with the id assigned to the account, referred to as the "Organisation Account Id" or "OAID" for short.

Below the OAID, the first separation is between [config](Config-Tree) and [infrastructure](Infrastructure-Tree) information. The config tree covers blueprint and application settings information while the infrastructure tree holds credentials and the outputs of any stacks that are created.

The next level in the config and infrastructure represents the project being deployed and the account into which it is being deployed. The project directory is named using the project id, while the account directory is again named using the OAID.


