1. In Starter repo - [`start.openliberty.io/server.xml`](http://start.openliberty.io/server.xml) add in
    `<cors allowedOrigins=“http://localhost:4000/,….`.
2. cd `start.openliberty.io`> and then run the command `mvn -B package`
3. copy `openliberty-starter-1.0-SNAPSHOT.war` from `start.openliberty.io/target/` and paste inside starter server ie;  starter/apps/openliberty-starter-1.0-SNAPSHOT.war
4. As step1 make change inside `starter/server.xml` where Starter Server is created
5. At `Openlibertyio` repo `src/main/content/_assets/js/builds.js`
   change this line as "var starter_domain = 
    isStagingSite() ? 'https://staging-starter.mybluemix.net' : 'https://localhost:9443'";`
6. In `scripts/jekyll_serve_dev.sh` change `0.0.0.0` as `localhost` for consistency
7. Run Starter server `./server run starter` which runs in port `9443`
8. Now run openlibertyio site `rm -rf _site && ./scripts/jekyll_serve_dev.sh` which runs in port `4000`