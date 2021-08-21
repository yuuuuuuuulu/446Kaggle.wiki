This is a guide for setting up the developer environment for DataSpread as of release v0.5. The instructions also include additional information for help installing some required software.

### Required Software
* [Apache Maven][maven] >= 3.5.0
* [Apache Tomcat][tomcat] >= 8.5.4
* [IntelliJ][intelliJ] = Ultimate
* [Java Platform (JDK)][java] >= 8
* [NodeJS][node] >= 10.9
* [PostgreSQL][postgres] >= 10.5, < 11
* [PostgreSQL JDBC driver][jdbc] = 42.1.4

## Instructions

1.  Install [NodeJS](https://nodejs.org/en/download/) (version 12 recommended), [Java Platform (JDK)][java], and [Apache Maven][maven].

2.  Install [PostgreSQL](https://www.postgresql.org/download/) == 10. 
    * For Mac, [Postgres.app](http://postgresapp.com/) is a quick way to get PostgreSQL working, so you can skip installing PostgreSQL directly. 

        *  Install the version of Postgres.app that supports PostgreSQL v10. Open the application and create a new v10 PostgreSQL server, if there is not one already, by expanding the sidebar and pressing the + button on the bottom left.

        ![](https://lh5.googleusercontent.com/Tc8iumiCyLsYS9XrOGGxrG0g9E-EwfgF7tswjq8H3xNyz-QgYFO9_KkpUIwiOWNju-YJgphSJcnzLMpVWD07Fjj5d3fv3nkAAUqlD_pXZIOrpcS10rDj8shCDpYRgSdotdA0AY2E)

    * For Windows and other operating systems, install [PostgreSQL](https://www.postgresql.org/download/) and launch the application.

3.  Create a database and a user who has access to the database within PostgreSQL. Record and remember the database name, username, and password. Typically when you have PostgreSQL installed locally, the password is blank.

    PostgreSQL commands to refer to for help (exclude beginning and ending `, replace words enclosed in <>):
        
        `\du`: Lists users

        `\l`: Lists databases

        `\q`: Quit postgres

        `\c <DATABASE> <USER>`: Connect to database <DATABASE> as user <USER>. Can be called when already connected to a database.

        `CREATE DATABASE <DATABASENAME>;`: Creates database with name <DATABASENAME>

        `CREATE ROLE <USERNAME> WITH SUPERUSER LOGIN PASSWORD '<PASSWORD>';`: Creates a superuser with username <USERNAME> and password <PASSWORD>

        `GRANT ALL PRIVILEGES ON DATABASE <DATABASENAME> TO <USERNAME>;` : Gives user of name <USERNAME> all privileges on database of name <DATABASENAME>

        `REVOKE ALL PRIVILEGES ON DATABASE <DATABASE> FROM <USER>; DROP USER <USER>;`: Removes all privileges from <USER> on database <DATABASE> and deletes the user.

    1. Start any PostgreSQL v10 server e.g. `postgres`, which should bring you to a Terminal window

    ![](https://lh3.googleusercontent.com/t8FnJKfcP2Z4VneVeZiamCgkla8kaVc-xR-MgnX2JqYkvnlQDDQXqiMn62iu3iWkLAYL4qnEl_VB5nauCyFXNDrZi1GSTeCD9URQDAzu7KtMTG6JhyYkMp7TNTPWQFvxJ_AjFppa)

    2. Create a database with any name. Ex. `CREATE DATABASE dataspread;`

    3. Create a superuser with any name. User accessing the database must be a superuser. Ex. `CREATE ROLE dataspreaduser WITH SUPERUSER LOGIN PASSWORD '';`

    4.  Grant privileges to the user on the database. Ex. `GRANT ALL PRIVILEGES ON DATABASE dataspread TO dataspreaduser;`

    ![](https://lh6.googleusercontent.com/5yPtePFBN2Ka1tBRY5etrM8-b_-onsU-6gtbq_ArmeoApJraWAqEOkW6Y5BHkUaNOySfQgKfwss6b6SBVeOUG9ZJXk3bXJwkUfd_UsxyxJZL2fd-UgVdHkjIApoXoLsmEiZBWsUU)

    5. These credentials will be used for the Apache Tomcat configuration

4.  Install Apache Tomcat. You can use the guide [here](https://www.ntu.edu.sg/home/ehchua/programming/howto/Tomcat_HowTo.html). Make a note of the directory where tomcat is installed. This directory is known as `TOMCAT_HOME` in all documentation.

    1.  Download the latest version of Tomcat 9 from <https://tomcat.apache.org/download-90.cgi>. You can click on the `tar.gz` link under Binary Distributions > Core.

    2.  You can skip the steps in the guide, but note the directory you want tomcat to be installed in.

5.  Update the Tomcat configuration. You need to update the following file, which is present in the conf folder under `TOMCAT_HOME` folder.

    1.  Update conf/context.xml by adding the following text at the end of the file before the closing XML tag.

            <Resource name="jdbc/ibd" auth="Container"
                      type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"
                      url="jdbc:postgresql://127.0.0.1:5432/<database_name>"
                      username="<username>" password="<password>"
                          maxTotal="20" maxIdle="10" maxWaitMillis="-1" defaultAutoCommit="false" accessToUnderlyingConnectionAllowed="true"/>

    2.  Replace <database_name>, <username> and <password> with your PostgreSQL installation's database name, user name and password respectively. Using credentials (blank password) from earlier example:

            <Resource name="jdbc/ibd" auth="Container"
                      type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"
                      url="jdbc:postgresql://127.0.0.1:5432/dataspread"
                      username="dataspreaduser" password=""
                          maxTotal="20" maxIdle="10" maxWaitMillis="-1" defaultAutoCommit="false" accessToUnderlyingConnectionAllowed="true"/>

6.  Copy postgresql-42.1.4.jar (Download from [here](https://repo1.maven.org/maven2/org/postgresql/postgresql/42.1.4/postgresql-42.1.4.jar)) to lib folder under `TOMCAT_HOME`. It is crucial to have the exact version of this file.

7.  Install IntelliJ Ultimate. You can get the educational account by applying [here](https://www.jetbrains.com/shop/eform/students).

8.  Check out this repository if you haven't already and open the directory using IntelliJ.

9.  Enable Tool Bars and Tool Buttons in the IntelliJ view. On the right toolbar, click on Maven project and import the dependency.

    1.  Open the Maven toolbar on the side. Click the `execute maven goal` button and run `mvn clean install`

    ![](https://lh6.googleusercontent.com/tLnhqUpyzc_LTGYcxx0fouKn1-OaPaBuEXcREi6vhtG4Ri7nXtkOV19JDzdwyTXiV2tzhHpoimY_Subi9WnhukC7qIJSr_cGXEHYjoZ_xLYiwYMNlTOOodDarcDMBm8J2WJoP-Dm)

    ![](https://lh5.googleusercontent.com/0jAPvQbpSOnyLmu1zkd9MIC5TNkOzSbO9EIJsv6IsmYwSunFHFEwadHI3FkQFQWAKehibjy6jHsRY7jtNLISUIpsQSejVqNkSfEE_E8WxBjP1CIAXNuBlNFLGI9XUyhVB_AYHyJO)

    2.  Under the Run menu, click `Edit Configurations...`, add a new configuration using the + button, and select Tomcat Server > Local.

    ![](https://lh5.googleusercontent.com/-dX8ULOXRtPJPM46XauRUmZKroAwI1hQi7WDDwgcEibVBOAKNRkmlIFHSNIjVrgd4DoIu2rgcpG5I1jxeFp98NhaNxW8DZgLlZV6roVQKGYiVxqjbCo-999-0v9733XZ8Fr8yMZj)

    Under the `Deployment` section, use the webapp:war exploded as the artifact with the `Application Context` field set to `/`. Setting the `Application Context` to any other value may lead to the app displaying a blank screen when deployed.

![](https://lh3.googleusercontent.com/mlt62iqswJI7D9NJoQOWgO1caSRj9167FA5WvNGTfKTsQqGZRD67sK7_5GMRhuUbigeCtWbiLuzXAwaTfYi0GOBfFshpnqI6nK0qavM7UgM34Qs8KOW_tJiR_zW0IgwXNoCmhYrg)

![](https://lh5.googleusercontent.com/EQo3nKuFJVf1j11EqvQbXdnZixlXXGKKcA4jbRQB3K7GV2uJvA7hFIkp4SkWavqVQhncDT-s5Fg2SXfdJjmefXMtWimDfy4YotaAW1B7VlwAlW6eWuskU8mtrwd05tVznWdXg4vP)

10.  Now you are ready to run the DataSpread program. Run the application and a new webpage will automatically pop up. If not, you can also type in [http://localhost:8080](http://localhost:8080/) in any browser. When running DataSpread, make sure the PostgreSQL server you specified in the Tomcat `conf/context.xml` is running in the background.

![](https://lh3.googleusercontent.com/eQHmjfXEMEgsaUa3dqkOlLQOetAi9KpzzJ6sThlqExG_GHOJ6x8OUfYvL7fxQR2vJ8J6731Q_zReQD0IeCsUe-7Db-Qo-Rp6tapbcDJ3h2xQQKzplqgRBKsXK9rVNZnf-nr4h-9s)

This is what the application looks like when it is running!

![](https://lh4.googleusercontent.com/6-NU5xWFApyHgiqe72bSyT2kW28oPXJEuYsyd6xTvB8LmpAR2g8v7RPKRTrZfQyyvH9TVmo1i_pjm8eKqI-7QNHww0i_Gg-ISdMv4aeVCZAUSAmYeQc4hpbJ0ghAmWvTzaijGXI2)

License
----
MIT

[intelliJ]: https://www.jetbrains.com/idea/download/
[intelliJ account]: https://www.jetbrains.com/shop/eform/students
[install_loc]: http://localhost:8080/DataSpread_war/
[tomcat_install]: https://www.ntu.edu.sg/home/ehchua/programming/howto/Tomcat_HowTo.html
[postgre_install]: https://wiki.postgresql.org/wiki/Detailed_installation_guides
[Postgres.app]: http://postgresapp.com
[jdbc]: https://repo1.maven.org/maven2/org/postgresql/postgresql/42.1.4/postgresql-42.1.4.jar
[tomcat]: http://tomcat.apache.org/download-80.cgi
[java]: https://www.oracle.com/java/technologies/javase-downloads.html
[postgres]:https://www.postgresql.org/download/
[siteinfo]: http://kite.cs.illinois.edu:8080
[zksite]: https://www.zkoss.org/product/zkspreadsheet
[postgressite]: https://www.postgresql.org/
[warlink]: https://github.com/dataspread/releases/releases
[dataspread-github]: http://dataspread.github.io
[dataspread-site]: http://data-people.cs.illinois.edu/dataspread.pdf
[maven]: https://maven.apache.org/install.html
[node]: https://nodejs.org/en/download/current/