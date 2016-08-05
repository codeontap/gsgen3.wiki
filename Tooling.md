Because CloudFormation templates use the JSON format, gsen3 uses JSON as its native data format. Information captured in JSON files is processed via two JSON aware tools - the [freemarker](http://freemarker.org/) template engine and the jq filter utility.

Freemarker uses a JSON compatible internal data model and permits the direct import of JSON files into this model. While freemarker is provided as a Java library, gsgen3 provides a wrapper  around this to permit its use as a cli tool. gsgen3 thus requires access to a Java runtime environment.

jq is described as a "sed for JSON". It allows command line manipulation of JSON files using a filter paradigm very similar to that used by sed. Importantly, it also supports the ability to merge JSON files with hierarchical override where the presence of attributes in one file can override those of another. 

At an operational level, gsgen3 is a collection of bash scripts, permitting it to operate natively on Linux and Mac systems, as well as in the environment on Windows provided by git bash.

The scripts operate on a standard directory structure, with the question of how this directory structure is established and maintained outside the scope of the gsgen3 scripts. A separate collection of scripts is provided by gsgen3-jenkins, which overlays gsgen3 with an opinionated set of Jenkins jobs  for project deployment and storage of the directory structure in a collection of github based repositories.
