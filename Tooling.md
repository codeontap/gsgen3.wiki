Because CloudFormation templates use the JSON format, gsen3 uses JSON as its native data format. Information captured in JSON files is processed via two JSON aware tools - the [freemarker][] template engine and the [jq][] filter utility.

# Freemarker

[Freemarker][] comes as a Java based library which uses a JSON compatible internal data model. gsgen3 provides a [wrapper][]  around this to permit its use as a cli tool. gsgen3 includes the wrapper as a jar file (which in turn contains the freemarker library), so the only requirement to run the cli is to have access to a Java run-time environment. 

If the cli finds a provided variable (-v) corresponds to a valid filename, it passes the contents of the file to the freemarker engine, otherwise the variable value is passed to the engine. This behaviour can be overridden by providing a "raw" variable (-r) whose value will always be passed as is through to the freemarker engine.

# jq 

[jq][] is described as a "sed for JSON". It allows command line manipulation of JSON files using a filter paradigm very similar to that used by sed. Importantly, it also supports the ability to merge JSON files with hierarchical override where the presence of attributes in one file can override those of another. 

jq is expected to be available on the path. gsgen3 has been tested with jq 1.5.

# dos2unix

Occasionally, it is necessary to ensure files comply with a particular line ending convention. In this situation, gsgen3 assumes the availability of the dos2unix utility on the path.

# Bash scripts

At an operational level, gsgen3 is a collection of bash scripts, permitting it to operate natively on Linux and Mac systems. It can also be used in Windows via the use of git bash, or an equivalent \*nix based virtual environment.

# gsgen3-jenkins

gsgen3 operates on a standard directory structure, with no assumption about how this directory structure is established and maintained. A separate collection of scripts is provided by [gsgen3-jenkins][jenkins], which overlays gsgen3 with an opinionated set of Jenkins jobs for project deployment and storage of the directory structure in a collection of github based repositories.

[freemarker]: http://freemarker.org/
[jq]: https://stedolan.github.io/jq/
[wrapper]: https://github.com/codeontap/gsgen3-freemarker-wrapper
[jenkins]: https://github.com/codeontap/gsgen3-jenkins