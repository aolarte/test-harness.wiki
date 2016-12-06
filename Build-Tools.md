# Gradle


## Force dependency refresh
`gradle build --refresh-dependencies`

## Publish to Maven Local repo

`apply plugin: 'maven-publish'`

`gradle publishToMavenLocal`

## Import dependency from file

`compile files('path.jar')`