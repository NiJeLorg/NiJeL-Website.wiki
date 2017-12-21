To host and run the website on the server we make use of two applications
1. Nginx - a free, open-source, high-performance HTTP server and reverse proxy, as well as an IMAP/POP3 proxy server. 
1. pm2 - a production process manager for Node.js applications with a built-in load balancer.

Follow the following steps to setup the application on the server
* Install Nginx on the ubuntu server. Helpful instructions can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04)
* Install nodejs on the ubuntu server. Instructions can be found [here](http://nodesource.com/blog/installing-node-js-8-tutorial-linux-via-package-manager/)
* Install pm2 on the server. Helpful instructions can be found [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04)
* Clone the repo to a directory on the server
* Run npm install to install app packages
* Run gulp build to bundle assets
* Start application using pm2. [instructions](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04)
* Use nginx to reverse proxy to pm2 application instance. [instructions](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04)

NB:// Make sure the .env file is properly filled in as per the README


