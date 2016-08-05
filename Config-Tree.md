The next level in the config and infrastructure represents the project being deployed and the account into which it is being deployed. The project directory is named using the project id, while the account directory is again named using the OAID.

On the config branch, the account directory holds the organisation and account file while the project directory holds the project file. Under these are the solutions and deployments directories. 

The solutions directory holds the solution file and if the architecture is docker based, a partial freemarker template to create the project specific container definitions referenced in the solution file. It also holds a sub-directory per segment containing the segment file, named using the segment name. In special circumstances, there may be a specific solution file per segment directory, rather than a common file in the solutions directory.

The deployments directory holds any default configuration for all segments as well as a sub-directory per segment, again named using the segment name. Each segment then holds a directory per application slice for which additional configuration information is provided. A slice directory may contain a slice.ref file holding the id of the slice whose configuration should be shared with the current slice. Alternatively it may contain the config file for the specific settings for the slice. Finally, the slice directory may contain a build.ref file, containing the unique reference to the code (typically a git commitid) to be deployed as part of this slice.

If there is shared infrastructure deployed in the account, its config will be held in the same directory structure under the account directory - the account directory then doubles as a project directory in this case.

