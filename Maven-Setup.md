1. Add the repository URL to your repositories list:
   ```gradle
   repositories {
     maven {
       url = "https://purplecreate.github.io/maven/"
     }
   }
2. Add Create: Tramways as a dependency:
   - Common (for multiloader setups)
     ```gradle
     modCompileOnly("purplecreate.tramways:tramways-common:0.2.1-mc1.20.1-common-1")
     ```
   - Fabric
     ```gradle
     modCompileOnly("purplecreate.tramways:tramways-fabric:0.2.1-mc1.20.1-fabric-1")
     ```
   - Forge
     ```gradle
     modCompileOnly("purplecreate.tramways:tramways-forge:0.2.1-mc1.20.1-forge-1")
     ```