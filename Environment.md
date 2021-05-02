The mapping environment is a Git repository with the Gradle build system. The **Compass** plugin is installed through the buildscript.

The environment in the working directory is designed to hold the mapping data for a specific Minecraft version, as configured through the `compass` extension in the buildscript. It is intended that versions are managed by using different branches in the Git repository.

There are three main directories:

+ The **production data storage directory** (`storage/`), containing the mapping data in obfuscated names.
+ The **inputs directory** (`inputs/`), containing the input files used in the generation of the staging mapping data. *Ignored by Git.*
+ The **staging data directory** (`staging/`), containing the mapping data as modified by the input files. *Ignored by Git.*

Production vs. Staging
-------

The mapping environment has a distinction between the *production* mapping data and the *staging* data.

The **production** data is the mapping data tracked by Git, and is the definitive version of the data. This is not modified directly by neither the user nor Compass, but the staging data is promoted to this after verifications are done (by the user and by the program).

The **staging** data is a copy of the production mapping data, which may be modified by the input files. This allows a flexible system of using the input files to gradually introduces changes in batches, and to avoid modifying the production data until the user is satisfied with their changes. This is ignored by Git.

Exports can be produced from either data stage. An export produced from the staging data will be marked and timestamped, to clearly differentiate this from actual production exports.

*As a side-note*, because Git is configured to ignore the staging data, this can be used to compare data across different commits, by first generating staging data without any inputs, then checking out to the desired commit. Through this, the prodution mapping data matches the commit, while the staging data from the previous state is retained.

## Workflow Overview

1. The mappings environment repository is cloned.
2. The user places input files into the inputs subdirectory of the versioned directory for the Minecraft version they are working for.
3. The user executes the task to generate the staging mappings data file from the files in the inputs directory and the production mappings data file.
4. The user performs the necessary validation checks using tasks or manually. 
	- The user can add more files in the inputs directory and re-execute the staging data generation task and perform more validation if they choose to do so.
5. Once the staging data is ready, the user executes the task to promote the staging data to production.
6. The user creates a commit with the current state of the Git repository.
