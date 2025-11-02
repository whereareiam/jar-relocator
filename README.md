# jar-relocator

> This is a maintained fork of [lucko/jar-relocator](https://github.com/lucko/jar-relocator).

A Java program to relocate classes within a jar archive using ASM. (effectively a standalone implementation of the
relocation functionality provided by the [maven-shade-plugin](https://maven.apache.org/plugins/maven-shade-plugin/).)

Shading allows Java developers to include both their app *and* library dependencies in one "uber" jar archive. This
means dependencies are always available without needing to append them onto the classpath manually. However, this can
cause problems if duplicate copies of the same class are on the classpath at the same time.

To address this issue, you can relocate the "shaded" classes to your own package/namespace in order to prevent
conflicts.

### Why not just use the maven-shade-plugin?

If you can relocate at build time - you should.

However, there are times where you might want to relocate at runtime, or at some other stage. My usecase is the app
downloading dependencies dynamically from a repository on first startup, and needing to relocate then.

### Usage

jar-relocator is available from the whereareiam Maven repository.

#### Maven

Add the repository to your `pom.xml`:

```xml

<repositories>
    <repository>
        <id>whereareiam-releases</id>
        <url>https://maven.whereareiam.me/release</url>
    </repository>
</repositories>
```

Add the dependency:

```xml

<dependency>
    <groupId>me.lucko</groupId>
    <artifactId>jar-relocator</artifactId>
    <version>1.9</version>
</dependency>
```

#### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://maven.whereareiam.me/release")
}

dependencies {
    implementation("me.lucko:jar-relocator:1.9")
}
```

#### Gradle (Groovy DSL)

```groovy
repositories {
    maven {
        url 'https://maven.whereareiam.me/release'
    }
}

dependencies {
    implementation 'me.lucko:jar-relocator:1.9'
}
```

```java
import me.lucko.jarrelocator.JarRelocator;
import me.lucko.jarrelocator.Relocation;

import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class Bootstrap {

	public static void main(String[] args) {
		File input = new File("input.jar");
		File output = new File("output.jar");

		List<Relocation> rules = new ArrayList<>();
		rules.add(new Relocation("com.google.common", "me.lucko.test.lib.guava"));
		rules.add(new Relocation("com.google.gson", "me.lucko.test.lib.gson"));

		JarRelocator relocator = new JarRelocator(input, output, rules);

		try {
			relocator.run();
		} catch (IOException e) {
			throw new RuntimeException("Unable to relocate", e);
		}
	}

}
```
