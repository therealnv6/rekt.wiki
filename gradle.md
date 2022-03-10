def versionPlatform = "2349ba38f9" // this is the version of the rekt you're using - releases can be used, or commit hash.

repositories {
    maven {
        url "https://jitpack.io"
    }
}

dependencies {
    platforms.forEach {
        implementation "com.github.devrawr:rekt:${versionPlatform}"
    }
}