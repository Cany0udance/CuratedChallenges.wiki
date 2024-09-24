Adding challenges to your own mod is easy, whether you want to create more challenges for the base game characters or create challenges for an entirely separate modded character.

First, you'll have to add Curated Challenges as a dependency to your IntelliJ project. You can do this in the pom.xml class under the "dependencies" section. It may look something like this:

```java
        <dependency>
            <groupId>CuratedChallenges</groupId>
            <artifactId>CuratedChallenges</artifactId>
            <version>1.0.0</version>
            <scope>system</scope>
            <systemPath>C:/Program Files (x86)/Steam/steamapps/common/SlayTheSpire/mods/CuratedChallenges.jar</systemPath>
        </dependency>
```