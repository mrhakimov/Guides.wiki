## Installing Apache Maven
Download Maven package [here](http://maven.apache.org/download.cgi).

Run `unzip apache-maven-3.6.3-bin.zip` or `tar xzvf apache-maven-3.6.3-bin.tar.gz` to unarchive distribution archive.

Run `mvn -v` to check.

## Configuring Maven in Intellij IDEA

* You can add maven to your project: Right-click on the project folder -> __Add Framework Support__ -> Maven. Choose Maven version __3__, usually it set by default. Then click on __Importing__ and _set JDK_.

* Default release version of Maven compiler plugin is 5, but you will probably need a higher version to compile your project correct. You can set release version by hand adding code below in ___pom.xml___:
 ```xml
<build>
        <plugins>
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.0</version>
                <configuration>
                    <release>1.8</release>
                </configuration>
            </plugin>
        </plugins>
    </build>
```
Here I am setting release version to 1.8, but you can set it to whatever you want starting from 1.6.

## How to add dependencies to the Maven project?
I recommend you to use [mvnrepository.com](https://mvnrepository.com/) to generate code for adding dependency you need.

**Example** (Google JSON-simple library):
```xml
<!-- https://mvnrepository.com/artifact/com.googlecode.json-simple/json-simple -->
<dependency>
    <groupId>com.googlecode.json-simple</groupId>
    <artifactId>json-simple</artifactId>
    <version>1.1.1</version>
</dependency>
```