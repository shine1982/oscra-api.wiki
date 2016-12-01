# Why Heroku ?
Support most common languages, especially for our environment: NodeJS + Java

A list of supported modules:
https://devcenter.heroku.com/start

A disadvantage about database in heroku is, heroku support PostgreSql prefectly, but not MySQL, if you want to deploy MySQL, then either by migrating to postgresql via plugin, or by converting to PostgreSql

A bonus is we can use ssh to connect to instance, `heroku run bash`(should add ssh key before the connection)
# Pre-acquired
* [Tutorial of common java app deployment](https://devcenter.heroku.com/articles/getting-started-with-java#introduction) 
* [Installtion of heroku-cli](https://devcenter.heroku.com/articles/getting-started-with-java#set-up)

# How to deploy Java web application ?
## Create a war for the java spring-boot web application
* The main entry class should extends the "SpringBootServletInitializer" class to support servlet container(servlet Version>3.0, servlet version < 3.0 should add the web.xml file)
`public class Application extends SpringBootServletInitializer`
* Then override the method
`@Override
 protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(Application.class);
 }`
*  Add in pom.xml
`<packaging>war</packaging>`
`<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
        </dependency>`

## Deploy with heroku plugin 
The simpliest way I found, or you can use git as the common way in heroku to deploy, so here I introduce the way using heroku-cli-deploy.

## Installation Heroku plugin heroku-cli-deploy

## [War deployment](https://devcenter.heroku.com/articles/war-deployment)
`heroku war:deploy <path_to_war_file> --app <app_name>`

# Deploy MySQL database to Heroku
In fact, Heroku supports PostgreSQL, but it does not support MySQL directly. 
Then two options: 
* transform MySQL to PostgreSQL
* Use add-on to support MySQL

## Using ClearDB MySQL with SSL
[ClearDB MySQL Tutorial](https://devcenter.heroku.com/articles/cleardb)

[Java MySQL SSL settings](https://dev.mysql.com/doc/connector-j/5.1/en/connector-j-reference-using-ssl.html)

[Difference between truststore and keystore](http://javarevisited.blogspot.fr/2012/09/difference-between-truststore-vs-keyStore-Java-SSL.html)

[How to use keytool](https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html)

### Where to find the Java cacerts on Mac
`jdk_home = "/usr/libexec/java_home"`

`jdk_home/jre/lib/security`

### Process to import cleardb cacert into java cacerts(truststore) and generate keystore
import clear-db CA cert into truststore "cacerts"

`keytool -import -alias ClearDBCacert -file ./ClearDB/cleardb-ca.pem -keystore cacerts`

transform client cert to the form "der" via oenssl

`openssl x509 -outform DER -in ./ClearDB/b897e7e3d11047-cert.pem -out b897e7e3d11047-cert.cert`

`keytool -genkey -keyalg rsa -alias cleardbClientCertificate -keystore keystore`