1. Download the `starter.zip` from this repo, unzip it, and add it as a server to your wlp instance.
1. Run `mvn -B package` in this repo to build a new `openliberty-starter-1.0-SNAPSHOT.war` file with your changes.
1. Move the `openliberty-starter-1.0-SNAPSHOT.war` file from the `start.openliberty.io/target` directory to the apps directory of the server created by `starter.zip`
1. Start the server with `./server start starter`
1. Visit https://losthost:9443/api/start/info to confirm the API is healthy