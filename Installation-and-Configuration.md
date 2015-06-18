To install similarity, follow these steps.

# Downloading

* Download the latest release from [the releases page](https://github.com/GuerrillaAnalytics/similarity/releases)
* extract the archive file

# Installation

* in the `dist` folder you will find a distribution archive file.
* unzip the distribution archive and execute each SQL file in order in the database you wish to load the functions into.

# Installation using the Ant build file

* In the root folder of the project, you will find a `build.properties` file. This contains configuration settings for the build file.
* Edit the configuration settings in this file as per the instructions commented within the file. In particular you will have to set the database connection scripts 
* Execute [Apache Ant](https://ant.apache.org/) from the root of the project with the following option

	`ant install`
	
This will execute the installation scripts against the database and run a test script to make sure all functions have been installed. 
