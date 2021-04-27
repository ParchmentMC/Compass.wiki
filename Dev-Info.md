## Environment

The mapping environment is a Git repository with the Gradle build system. The **Compass** plugin is installed through the buildscript.

The version storage directory is the `versions/` folder underneath the project root. It contains subdirectories, each named after the Minecraft version that they hold data for ('versioned subdirectories').

Each versioned subdirectory contains the following files and directories:

+ The **production mappings data file** (`data.json`), containing the raw mapping data and associated metadata.
+ The **version manifest** (`manifest.json`), downloaded automatically by Compass and ignored by Git.
+ The **inputs directory** (`inputs/`), where input files are placed for the generation of the staging mappings data file.
+ The **staging directory** (`staging/`), containing the files during staging. Ignored by Git.
+ The **staging mappings data file** (`staging/data.json`), containing the raw mapping data and associated metadata, generated rfom the production mappings data file and the files in the inputs directory.
+ The **finished inputs directory** (`finished/`), where input files are moved from the input directory after processing and promotion of staging data to production. Ignored by Git.
+ The **client obfuscation map** (`mojmap/client.txt`), downloaded from Mojang. Ignored by Git.
+ The **server obfuscation map** (`mojmap/server.txt`), downloaded from Mojang. Ignored by Git.

## Staging

The mapping environment provides a distinction between the *production* data and the *staging data*.

- The **production data** (in the form of the production mappings data file) contains the version of the mappings data as tracked by Git and used in automated workflows to create the mapping data exports.
- The **staging data** (in the form of the staging mappings data file) contains a version of the production data, as modified by the input files from the input directory.

Mapping exports produced from staging data will be timestamped and marked as such.
After the user feels that the staging data is clear for production, they may execute the task to _promote_ the staging data to production data. In this case, the staging data is copied over to the production data mapping file, and the files in the input directory are moved to the finished inputs directory.

## Workflow Overview

1. The mappings environment repository is cloned.
2. The user places input files into the inputs subdirectory of the versioned directory for the Minecraft version they are working for.
3. The user executes the task to generate the staging mappings data file from the files in the inputs directory and the production mappings data file.
4. The user performs the necessary validation checks using tasks or manually. 
	- The user can add more files in the inputs directory and re-execute the staging data generation task and perform more validation if they choose to do so.
5. Once the staging data is ready, the user executes the task to promote the staging data to production.
6. The user creates a commit with the current state of the Git repository.
