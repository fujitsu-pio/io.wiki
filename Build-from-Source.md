#### Retrieve Source

Clone this repository (https://github.com/personium/io.git)

```bash
$ git clone https://github.com/personium/io.git
```
#### core

Run maven package, then `core/target/dc1-core.war` is created.

```bash
$ cd ./io/core
$ mvn package -DskipTests=true
```

#### engine

Run maven package, then `engine/target/dc1-engine.war` is created.

```bash
$ cd ./io/engine
$ mvn package -DskipTests=true
```