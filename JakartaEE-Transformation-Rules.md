Transformation steps are performed by default on all resources of the bundle jar.


Properties files are used to control the particular resources which are selected to be transformed, and to specify the particular updates which are to be made to each resource.

Five types of updates are currently supported.  These include:

1. Package renames
1. Package version updates
1. Bundle identity updates
1. Java class string updates
1. XML updates


## Package Renames

Package rename type updates are updates to class references to javaEE classes, where a reference to a javaEE class is changes to reference a jakarta class.


For example:
    javax.inject=jakarta.inject
    javax.servlet=jakarta.servlet
    javax.servlet.annotation=jakarta.servlet.annotation
    javax.servlet.descriptor=jakarta.servlet.descriptor
    javax.servlet.http=jakarta.servlet.http
    javax.servlet.resources=jakarta.servlet.resources 


Package renaming is performed on all class references which occur in class type resources, and which occur in manifest files.


Generally, what package renaming rules must be added for each new jakarta API which is being enabled.  The above cases are needed for the servlet API.


Updates 2: Package Version Updates:


Package version type updates are updates to the package version which appears in a bundle manifest.  This is a necessary update in addition to the replacement of javaEE package names, and occurs at the same time and in conjunction with the package name update.


For example:
jakarta.servlet=[5.0,6)
jakarta.servlet.annotation=[5.0,6)
jakarta.servlet.descriptor=[5.0,6)
jakarta.servlet.http=[5.0,6)
jakarta.servlet.resources=[5.0,6)


The particular versions are according to the versions of the jakartaEE packages.  Generally, these are updated to include a version number one higher.  As a reminder, [ ] is inclusive, and ( ) is exclusive.


Updates 3: Bundle Identity Updates:


These are updates to bundle manifest files which are made to internally rename the bundle.


For many bundles, the default rule should be used.  That is:
    *=*.jakarta,2.0,+" Jakarta",+"; Jarkata Enabled" 


The meaning of this default rule is to apply the manifest of all bundles which are invoked by the transformation tool, to update the bundle symbolic ID as specified by the bundle manifest to append ".jakarta', to set the bundle version to "2.0", to append " Jakarta" (including the space) to the bundle name, and to append "; Jakarta Enabled" (including the "; " characters) to the bundle description.


For example:


Bundle symbolic name:
com.ibm.ws.webcontainer.servlet.4.0
--> com.ibm.ws.webcontainer.servlet.4.0.jakarta
Bundle name:
WAS WebContainer
--> WAS WebContainer Jakarta
Bundle description:
WAS WebContainer 8.1 with Servlet 4.0 support
--> WAS WebContainer 8.1 with Servlet 4.0 support; Jarkata Enabled


Updates 4: Java Class String Updates:


These are updates to java string constants.


Updates are whole string replacements.  (This may be changed, depending on the need for more flexible update strategies.)


Whole string updates are performed in addition to string updates which are driven by package renames.


Updates 5: XML String Updates:


These are simple find/replace updates made to the text of XML files.


The XML files are treated as simple UTF-8 encoded text files, and are updated using a simple string substitution rule which replaces initial string values with final string values whereever the initial values appear in the XML text.


XML updates use a more sophisticated pattern for determine what substitutions are to be performed on particular XML files.  The pattern is to use a two-step set of rules files.  A top master rules file maps simple expressions to bottom rules files.  The bottom rules files map initial values to final values.


For example, the XML rules might be specified as:


The top master rules file ...
jakarta-xml-master.properties


... which points to three bottom specific rules files ...
server.xml=jakarta-xml-server.properties
web.xml=jakarta-xml-web.properties
*.xml=jakarta-xml-all.properties


... and for which "jakarta-xml-server.properties" contains initial-final value pairs which are to be used to update "server.xml" files, "jakarta-xml-web.properties" is used to update "web.xml" files, and "jakartaxml-all.properties" is used to update all XML files other than server.xml and web.xml files.


Globals Rules Files:


The current global rules files are located at:


Rules for package renames:
  dev/wlp-jakartaee-transform/rules/jakarta-renames.properties


Rules for package version updates:
  dev/wlp-jakartaee-transform/rules/jakarta-versions.properties


Rules for bundle identify updates:
  dev/wlp-jakartaee-transform/rules/jakarta-bundles.properties


Rules for resource selection:
  dev/wlp-jakartaee-transform/rules/jakarta-selections.properties


Rules for direct string updates:
  dev/wlp-jakartaee-transform/rules/jakarta-direct.properties


Rules for direct string updates:
  dev/wlp-jakartaee-transform/rules/jakarta-direct.properties


Master rules for xml updates:
  dev/wlp-jakartaee-transform/rules/jakarta-xml-master.properties


Additional rules for xml updates:
 dev/wlp-jakartaee-transform/rules/jakarta-xml-<tag>.properties


Transformer Presence in Open-Liberty


1) The transformer is brought into the open-liberty environment as project "wlp-jakartaee-transform".
An update to the transformer jar is affected by uploading a new version of the transformer jar to
https://na.artifactory.swg-devops.com/artifactory/webapp/#/artifacts/browse/tree/General/wasliberty-open-liberty/com/ibm/ws/jakartaee-transformer/
The new version must be updated to the "bnd.bnd" of the project.


2) The download obtains the JAR "wlp-jakartaeeTransformer.jar".  This JAR has two entry points:
com.ibm.ws.jakarta.transformer.JakartaTransformer
org.eclipse.transformer.Transformer


The "JakartaTransformer" entry point is used by open-liberty build scripts.


3) Open-liberty build scripts use the transformer in two modes:
To create jakarta versions of bundle jars within existing bundle projects.
To create jakarta versions of server configuration files and application files for FAT projects.


4) Creation of a jakarta bundle jar is triggered within a bundle project by adding the directive " jakartaeeMe: true" to the project "bnd.bnd" file.
Use of the directive triggers the task "jakartaeeTransform" as a new step following the creation of the bundle jar.  The effect is to use the transformer on the usual bundle JAR to create a jakarta version of the bundle jar.


Transformer invocation details are set by with "open-liberty/dev/wlp-gradle/subprojects/tasks.gradle".  Search for task "jakartaeeTransform" for details.
The name of the jakarta jar is the same as the name of the original bundle jar, but with the extension ".jar" replaced with the text ".jakarta.jar".
Rules data files are supplied to the transfomer using default rules data files found in project folder "rules":
jakarta-selections.properties
jakarta-renames.properties
jakarta-versions.properties
jakarta-bundles.properties
jakarta-direct.properties
jakarta-xml-master.properties
These rules files must start with jakarta to be copied for use by FAT transformation steps.


5) Running FAT tests using a jakarta server and using jakarta applications is triggered by adding "JakartaEE9Action" to the FAT test "RepeatTests" class rule.  Details for adding the action are provided at: https://github.com/OpenLiberty/open-liberty/wiki/FAT-tests#repeating-fat-tests-for-jakarta-ee-9


The action implementation is present at:
open-liberty\dev\fattest.simplicity\src\componenttest\rules\repeater\JakartaEE9Action.java


The action has two parts:
Update all server.xml configs under "autoFVT/publish/" to use EE 9 features
Invoke the Jakarta transformer on all EAR and WAR files under "autoFVT/publish/".


In preparation to running Jakarta FAT tests, a step was added to copy the standard Jakarta rules data to a folder for use when performing application transformations.  See:


open-liberty/dev/wlp-gradle/subprojects/fat.gradle


task addJakartaTransformerRules {
  mustRunAfter jar
  doLast{
    copy {
      from project(':wlp-jakartaee-transform').file('rules')
      include 'jakarta*.properties'
      into new File(autoFvtDir, 'autoFVT-templates')
    }
  }
}

