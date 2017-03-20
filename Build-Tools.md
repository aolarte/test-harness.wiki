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

# Maven

## Install jar locally

    mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> \
    -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>

## Wrapper

    mvn -N io.takari:maven:wrapper

Source https://github.com/takari/maven-wrapper