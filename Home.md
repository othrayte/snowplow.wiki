# SnowPlow
SnowPlow is an extension for VisualStudio that allows unit tests written using [igloo](http://igloo-testing.org/) to be run without leaving the IDE.

## How do I get SnowPlow?
_Option 1 - From within Visual Studio_
 1. Inside visual studio navigate to "Tools" > "Extensions and Updates..."
 2. Open "Online" > "Visual Studio Gallery" from the left pane
 3. Using the box in the top right search "snowplow"

_Option 2 - Download and install_
 1. Download the [latest release](https://github.com/othrayte/snowplow/releases/latest) `.vsix` file
 2. Double click on the `.vsix` file and follow the prompts

## How do I setup SnowPlow?
SnowPlow requires some initial configuration before it will detect unit tests.
 1. Add a `.plow` file to the build output folder or a parent folder of the build.
    E.g. myproject.plow
 2. Add a configuration line similar to the following. Containers not listed will be skipped.
```xml
<Configuration>
	<Binary file="MyProjectTests.exe" enable="true"/>
	<Binary file="MyProject.exe" enable="false"/>
</Configuration>
```
SnowPlow is used from the Unit Test Explorer in VisualStudio, for more details see https://msdn.microsoft.com/en-us/library/hh270865.aspx.

## My tests require a modified PATH / environment variables, help?
Enviroment variables can be modified per test container using the following syntax.
```xml
<Configuration>
	<Binary file="MyFinickyProjectTests.exe" enable="true">
		<EnvVar name="PATH" value="%SPECIAL_DIR%\bin;%PATH%"/>
	</Binary>
</Configuration>
```

