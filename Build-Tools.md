# Gradle

## Dependency tree

`gradle -q dependencies sub-module:dependencies`

## Force dependency refresh
`gradle build --refresh-dependencies`

## Publish to Maven Local repo

`apply plugin: 'maven-publish'`

`gradle publishToMavenLocal`

## Import dependency from file

`compile files('path.jar')`