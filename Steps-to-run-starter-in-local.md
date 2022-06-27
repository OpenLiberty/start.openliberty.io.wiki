1. In Starter repo - [`start.openliberty.io/server.xml`](http://start.openliberty.io/server.xml) add in
    `<cors allowedOrigins=“http://localhost:4000/,….`.
2. Add the above step in `starter/server.xml` where Starter Server is created
3. At `Openlibertyio` repo `src/main/content/_assets/js/builds.js`
   change this line as var starter_domain = isStagingSite() ? 'https://staging-starter.mybluemix.net/' : 'https://localhost:9443/';
4. In `scripts/jekyll_serve_dev.sh` change 0.0.0.0 as localhost for consistency
5. Run Starter server `./server run starter` which runs in port 9443
6. Now run openlibertyio site `rm -rf _site && ./scripts/jekyll_serve_dev.sh` which runs in port 4000