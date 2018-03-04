# Welcome to the FinTech wiki!

## Apache Fineract Installation for Development

### Apache ActiveMQ

>`wget http://www-eu.apache.org/dist//activemq/5.15.0/apache-activemq-5.15.0-bin.tar.gz`

>`cd apache-activemq-5.15.0`

>`./bin/activemq console`

### MySQL Configuration

>`:/>nano /etc/mysql/mysql.conf.d/mysqld.cnf`

>`[mysqld]`

>`sql_mode = ''`

### MySQL Create Default Tenants DB

>`mysql>create database mifostenant_default;`

>`mysql>create database mifosplatform_tenants;`

### Apache Tomcat Configuration

>`:/>cd ~`

>`:/>wget http://www-us.apache.org/dist/tomcat/tomcat-8/v8.5.28/bin/apache-tomcat-8.5.28.tar.gz`

>`:/>tar -zxvf apache-tomcat-8.5.28.tar.gz`

>`:/>cd apache-tomcat-8.5.28`

>`:/>nano conf/server.xml`

>`<GlobalNamingResources>`

>`<Resource type="javax.sql.DataSource" name="jdbc/mifosplatform-tenants" factory="org.apache.tomcat.jdbc.pool.DataSourceFactory" driverClassName="org.drizzle.jdbc.DrizzleDriver" url="jdbc:mysql:thin://localhost:3306/mifosplatform_tenants" username="root" password="password" initialSize="3" maxActive="10" maxIdle="6" minIdle="3" validationQuery="SELECT 1" testOnBorrow="true" testOnReturn="true" testWhileIdle="true" timeBetweenEvictionRunsMillis="30000" minEvictableIdleTimeMillis="60000" logAbandoned="true" suspectTimeout="60" />`

>`</GlobalNamingResources>`

>`:/>wget -O lib/drizzle-jdbc-1.4.jar http://central.maven.org/maven2/org/drizzle/jdbc/drizzle-jdbc/1.4/drizzle-jdbc-1.4.jar`

* Compile Apache Fineract

>`:/>cd ~`

>`:/>git clone https://github.com/apache/fineract.git`

>`:/>cd ~/fineract`

* Disable Https (Remove requires-channel="https")

>`:/>nano fineract-provider/src/main/resources/META-INF/spring/securityContext.xml`

* Update Tenants (default)

>`:/>nano fineract-provider/src/main/resources/sql/migrations/list_db/V1__mifos-platform-shared-tenants.sql`

* Add to the last line

> update tenants set schema_name = 'mifostenant_default', schema_server = 'localhost', schema_username = 'root', schema_password = 'password' where identifier = 'default';

* MySQL User

>`:/>nano fineract-provider/build.gradle`

>`project.ext.mysqlUser='root'`

>`project.ext.mysqlPassword='password'`

>`mifostenant-default to mifostenant_default`

* ActiveMQ Connection

> `nano fineract-provider/src/main/java/org/apache/fineract/notification/config/MessagingConfiguration.java`

> change localhost to your IP

* Packaging war file

>`:/>./gradlew war`

>`:/>cp ~/fineract/build/libs/fineract-provider.war ~/apache-tomcat-8.5.28/webapps`

* Start Tomcat

>`:/>~/apache-tomcat-8.5.28/bin/catalina.sh jpda start`

* Compile Community App

>`:/>sudo apt-get install nodejs-legacy npm`

>`:/>cd ~`

>`:/>git clone https://github.com/openMF/community-app.git`

>`:/>cd community-app`

>`:/>nano app/scripts/initialTasks.js (change https to http)`

>`:/>nano Gruntfile.js (change localhost to 0.0.0.0)`

>`:/>nano app/scripts/modules/configurations.js (remove /fineract-provider)`

>`:/>nano app/scripts/services/AuthenticationService.js (remove /fineract-provider)`

>`:/>nano app/scripts/services/ResourceFactoryProvider.js (remove /fineract-provider)`

>`:/>sudo npm install -g bower`

>`:/>sudo npm install -g grunt-cli`

>`:/>bower install`

>`:/>npm install`

>`:/>grunt serve`

# Should Be Good GO

### http://community-app:9002?baseApiUrl=http://fineract:8080&tenantIdentifier=default