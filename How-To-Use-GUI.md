## AEM project creation

As an example on how to use AEMDC the steps below show the integration of "Template 1: Landing Page" from 

	https://standards.usa.gov/page-templates/#landing-page

Prerequisites:
* Installation of AEMDC
* Installation of Maven
* Installation of Git
* Installation of [Adobe Consulting AEM Lazybones Templates](https://github.com/Adobe-Consulting-Services/lazybones-aem-templates)

## Step-by-step GUI Tutorial

This tutorial uses the AEMDC graphical user interface, however, you can also use the command line interface instead by using `aemdc` command.

1) Create a new AEM maven project "my-aem-project" using the Lazybones project creator.

    lazybones create aem-multimodule-project my-aem-project -PgroupId=com.headwire.myaem -PartifactId=my-aem-project -PuseNewNamingConvention=yes -PbundleInBundlesDirectory=no -PbundleArtifactId=my-aem-project.core -PcontentArtifactId=my-aem-project.ui.apps -Pversion=1.0.0-SNAPSHOT -PprojectName="My AEM Project" -PpackageGroup=my-aem-project -PaemVersion=6.2 -PappsFolderName=my-aem-project -PcontentFolderName=my-aem-project -PcreateEditableTemplatesStructure=yes -PconfFolderName=my-aem-project -PcreateDesign=yes -PdesignFolderName=my-aem-project -PcreateMainClientLib=yes -PcreateDependenciesClientLib=no -PenableCodeQuality=no -PcreateRunModeConfigFolders=no -PcreateAuthorAndPublishPerEnv=no -PreconfigureRootMapping=no -PincludeAcsAemCommons=no -PusingSlingModels=yes -PslingModelsPackage=com.headwire.myaem.core.model -PpurgeDamWorkflows=no

2) Create configuration properties.

Go to parent project "/my-aem-project" and create a configuration file:

    aemdc config

![aemdc-config.jpg](https://github.com/headwirecom/aemdc/wiki/images/aemdc-config.jpg)

This command creates the next configuration file.
    
    /my-aem-project/aemdc-config.properties

Modify it for your needs, for example

    TARGET_JAVA_PACKAGE_FOLDER={{TARGET_JAVA_FOLDER}}/com/headwire/myaem/core
    TARGET_OSGI_SUBFOLDER=/configuration

3) Checkout project with placeholders.

    aemdc

In the interactive mode clone the "aemdc-files" placeholders project from GitHub. 
![aemdc-files-gitclone.jpg](https://github.com/headwirecom/aemdc/wiki/images/aemdc-files-gitclone.jpg)

 Or use git clone command
 
    git clone https://github.com/headwirecom/aemdc-files.git ../aemdc-files
 
Modify the aemdc-file templates as needed for your project
 
4) Start AEMDC GUI.

    aemdcgui

