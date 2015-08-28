### Dependencies node ###

The dependencies node will divide dependencies into the three categories: compile, provided, runtime. These mimics [maven's dependency scopes](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#Dependency_Scope).

Consider the following build script:

```gradle
apply plugin: 'java'

repositories {
    mavenCentral()
}

sourceSets.main {
    compileClasspath += files("lib/serverAPI.jar")  // This will provided by the runtime environment
    compileClasspath += files("extDir")             // This is a directory
    compileClasspath += files("lib/hello.jar")
    
    runtimeClasspath += files("extDir")
    runtimeClasspath += files("lib/hello.jar")
    runtimeClasspath += files("lib/helloimpl.jar")  // Implementation required only in runtime
}

// Maven dependencies
dependencies {
    compile 'org.slf4j:slf4j-api:1.7.12'              
    runtime 'org.slf4j:slf4j-simple:1.7.12'         // Implementation required only in runtime
}
```

Its dependency node will look like:
TODO: Upload screenshot
