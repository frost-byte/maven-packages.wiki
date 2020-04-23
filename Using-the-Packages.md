# How to use the Packages

Adding Github hosted maven packages is not necessarily straightforward, at least at first glance.

## Personal Access Token
To start, you must create a **Personal Access Token** under your **Github Profile** via the Developer Settings.
The bare minimum privilege required for your Personal Access Token to allow you to use Github hosted Maven Packages is **read:packages**

## Local Maven Settings

Once your Personal Access Token has been created, you will need to edit or create a `settings.xml` file in your local install folder of maven on your OS.
In **Windows**, this can be found in your User folder, `C:\Users\user_name\.m2`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
        <servers>
            <server>
                <id>github</id>
                <username>github_username</username>
                <password>personal_access_token</password>
            </server>
        </servers>
</settings>
```
Pay close attention to the **id tag**, whatever name you use here, must be used in your pom when referencing the repository.
All this is necessary because Github requires an account and a token to download the artifacts.

## Project Configuration
Now, in the `pom.xml` of your project, you will need to add the following repository:

```xml
<repository>
    <id>github</id>
    <name>GitHub frost-byte Apache Maven Packages</name>
    <url>https://maven.pkg.github.com/frost-byte/maven-packages</url>
    <releases><enabled>true</enabled></releases>
    <snapshots><enabled>true</enabled></snapshots>
</repository>
```
Notice how the **id tag**, **github**, matches with the id that was specified in `settings.xml`

## Notes
One other thing to mention, once you're able to pull the artifacts from the repository, you might see the following
warning or message: `[WARNING] Could not transfer metadata net.frostbyte.artifact_name:module_name:version/maven-metadata.xml from/to frost-byte (https://maven.pkg.github.com/frost-byte/maven-packages): Not authorized"`

just ignore it, you should be able to import the package without any issues.

## Additional Links

* [TobseF's Maven Registry Example][1]
* [The Packages][2]
* [Configuring Maven to use Github Packages][3]

[1]: https://github.com/TobseF/github-plugin-registry-example
[2]: https://github.com/frost-byte/maven-packages/packages/
[3]: https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-apache-maven-for-use-with-github-packages