### Prerequisites
Currently our release processes is done by using the maven-release-plugin.

1. We perform a release through oss.sonatype.org. Follow the tutorial to get access to sonatype:
https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide
Make sure to follow steps 1-5.

2. Modify your settings.xml file located in your ~/.m2 folder or wherever your root maven directory is located.

```xml
<settings>
  ...
  <servers>
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>
    <server>
      <id>sonatype-nexus-staging</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>
  </servers>
  ...
</settings>
```
Make sure your-jira-id and your-jira-pwd are the same that you used when creating the jira in step 1.


### Performing the release
Once all the prerequisites have been completed, execute the following commands:
```
mvn release:clean release:prepare
```
It will prompt for release versions and next release versions. Once the command above succeeds, then you can execute the final command:
```
mvn release:perform
```
Note: A lot of people the first time would run into the following issue with PKIX. Look below in the troubleshoot section to find out how to resolve that issue.




### Troubleshoot
PKIX Issue:
If you try to execute ``` mvn release:perform ``` command and it fails with the following exception
```
PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target oss.sonatype.org
```
Or anything very similar that means that your java trusted certificates list (jsscerts) does not contain an exception for oss.sonatype.org. 
To resolve this we need to add the oss.sonatype.org certificate to our list of accepted certificates.
