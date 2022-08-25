Old instruction (please proceed to the new one below)
1. Download the `starter.zip` from this repo, unzip it, and add it as a server to your wlp instance.
1. Run `mvn -B package` in this repo to build a new `openliberty-starter-1.0-SNAPSHOT.war` file with your changes.
1. Move the `openliberty-starter-1.0-SNAPSHOT.war` file from the `start.openliberty.io/target` directory to the apps directory of the server created by `starter.zip`
1. Start the server with `./server start starter`
1. Visit https://losthost:9443/api/start/info to confirm the API is healthy

-----------------------
New
1. Run `mvn liberty:dev`

   This will do the following: 
   * build the `openliberty-starter-1.0-SNAPSHOT.war`
   * download and unzip the wlp to `start.openliberty.io/target/liberty` directory, 
   * create the defaultServer, copy the server.xml to `start.openliberty.io/target/liberty/wlp/usr/servers/defaultServer` directory, 
   * copy the .war to the apps directory of the server and start the server
1. Visit https://localhost:9443/api/start/info to confirm the API is healthy
1. To test the `app-name.zip` generated using `maven`, use the query params for ex. https://localhost:9443/api/start?a=app-name&b=maven&e=9.1&g=com.demo&j=8&m=5.0 
1. To test the `app-name.zip` generated using `gradle`, use the query params for ex. https://localhost:9443/api/start?a=app-name&b=gradle&e=9.1&g=com.demo&j=8&m=5.0

------------------------
To test the download app-name.zip
1. Unzip the downloaded `app-name.zip` & `cd` to inside the `app-name` directory
1. Add the `PropertiesResource.java` to `src/main/java/com/demo/rest` from this [sample](https://openliberty.io/guides/rest-intro.html#creating-the-restful-resource)
1. Run `gradlew libertyDev` or `mvnw liberty:dev`
1. Check the splash page http://localhost:9080
1. Go to http://localhost:9080/openapi/ui/
1. Go to http://localhost:9080/app-name/api/properties