> [!WARNING]
> This page is for DMentions 1.8. DMentions 2.0 has no public API yet.

[![](https://jitpack.io/v/desaxxx/DMentions.svg)](https://jitpack.io/#desaxxx/DMentions)
## Adding to Maven Project

```
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>
```
> [!NOTE]
> Latest version is at head of the page

```
<dependency>
  <groupId>com.github.desaxxx</groupId>
  <artifactId>DMentions</artifactId>
  <version>LATEST.VERSION.HERE</version>
</dependency>
```

## Adding to Gradle Project

```
dependencyResolutionManagement {
  repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
  repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
  }
}
```
> [!NOTE]
> Latest version is at head of the page

```
dependencies {
  implementation 'com.github.desaxxx:DMentions:LATEST.VERSION.HERE'
}
```