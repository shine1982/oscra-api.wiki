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