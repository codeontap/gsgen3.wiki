Scripts provided as part of gsgen3 are held in the root of the tree, with the masterdata file held in a data sub-directory, and freemarker templates held in the templates directory. The patterns directory is used by the scripts provided to assist in the creation and maintenance of the gsgen3 directory structure.

gsgen3 assumes that the current directory is within its directory structure at the time scripts are run. 
Where scripts accept parameters, they are designed such that the parameters can be defined beforehand as environment variables, with the script command line options providing an override on any existing values for the variables.
There are five major groups of scripts provided - support, directory tree management, CF template management, CF stack management, and ancilliary functions.

# Support

setContext.sh defines a number of environment variables based on what it can discover about the directory tree, and invokes jq to create the composite blueprint, stack outputs, credentials and configuration files. 

setStackContext.sh builds on setContext.sh and defines additional information required to manage CF stacks.

cleanContext.sh is intended to be run (typically in a trap handler) at the conclusion of any activity to remove temporary files, such as the composite files, from the directory tree.

manageJSON.sh is a wrapper around the jq utility to provide merging and formatting of JSON files.

manageCrypto.sh is a wrapper around the AWS CLI functions to manage encryption/decryption using KMS.

gsgen.sh is a wrapper around the freemarker cli utility (packaged as a .jar file), which is turn wraps the freemarker library. If the cli finds a provided variable corresponds to a valid filename, it passes the contexts of the file to the freemarker engine, otherwise the variable value is passed to the engine. This behaviour can be overriden by providing a "raw" variable whose value will always be passed as is through to the freemarker engine.
Directory tree management

initAccountConfiguration.sh supports the creation and update of the config branch of the gsgen3 directory structure at the account level.

initProjectConfiguration.sh supports the creation and update of the config branch of the gsgen3 directory structure at the project and segment level.

initAccountCredentials.sh supports the creation and update of credentials in the infrastructure branch of the gsgen3 directory structure at the account level.

initProjectCredentials.sh supports the creation and update of credentials in the infrastructure branch of the gsgen3 directory structure at the project and segment level.

syncAccountBuckets.sh populates the account level buckets used to support the initialisation of EC2 servers and the provision of credentials where ECS is used.

# CF template management

createTemplate.sh is the primary script used to create a CF template at one of the supported levels - account, project, segment, solution or application. Helper scripts are also provided for each level which simply invoke createTemplate with a specific value for the level.

# CF stack management

createStack.sh supports the creation of a CF stack and capture the resulting output.

updateStack.sh is used to update an existing stack and capture the updated output.

deleteStack.sh is used to delete an existing stack.

Scripts to invoke the necessary AWS functionality to manage CF stacks - create, update, delete

# Ancilliary functions

There are a number of ancilliary activities that are needed as part of the ongoing development and maintenance of projects. These typically act as wrappers around specific functions of the AWS CLI, drawing the required information from the gsgen3 directory structure.
