# Gradle

## Dependency tree

`gradle -q dependencies sub-module:dependencies`

## Force dependency refresh
`gradle build --refresh-dependencies`

Changing dependencies, `-SNAPSHOT` or `changing = true`, will be refreshed every 24 hours by default. To change this:

    configurations.all {
        resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
    }

## Publish to Maven Local repo

`apply plugin: 'maven-publish'`

`gradle publishToMavenLocal`

## Import dependency from file

`compile files('path.jar')`

## Running arbitrary commands

Using ```commandLine``` will search the path.
Using ```executable``` will NOT search the path.

# Maven

## Install jar locally

    mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> \
    -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>

## Wrapper

    mvn -N io.takari:maven:wrapper

Source https://github.com/takari/maven-wrapper

## Dependency Tree

Display the full dependency tree:

    mvn dependency:tree

# Skaffold

Running against GCR:

    skaffold dev --default-repo gcr.io/<PROJECT_ID>
    skaffold dev --default-repo gcr.io/<PROJECT_ID>/<DIRECTORY>