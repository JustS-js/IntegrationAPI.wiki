## Adding Via Gradle
```gradle
repositories {
    [...]
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    [...]
    modApi "maven.modrinth:integration-api:ABC"
}
```

Replace `ABC` with the version of Integration API desired, the versions of Integration API can be found at [Modrinth Page](https://modrinth.com/mod/integration-api)