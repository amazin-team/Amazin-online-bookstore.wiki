# Installation/Setup
1. Clone the Amazin-online-bookstore Git repo locally
2. Import the Amazin project into IntelliJ Ultimate IDEA
3. Install PostgreSQL
4. Start up the PostgreSQL database server
   * MacOS/Unix: `pg_ctl -D /usr/local/var/postgres start` and to later stop it use `pg_ctl -D /usr/local/var/postgres stop`
   * Windows: From an admin cmd window type `net start postgresql-x64-11` and to later stop it use `net stop postgresql-x64-11`
5. Create/initialize database so Spring app can connect to it
   * MacOS/Unix: `createdb -h localhost -p 5432 -U <username> springbootdb <password>`
   * Windows: `cd C:\Program Files\PostgreSQL\11\bin>` then `psql -U postgres`, type your postgres password from the postgres installation, then `CREATE DATABASE springbootdb; CREATE USER <username> WITH ENCRYPTED PASSWORD '<password>'; GRANT ALL PRIVILEGES ON DATABASE springbootdb TO <username>;`
6. Update environment properties to tell Spring app where to find database and how to connect to it in _application.properties_ file
   * `spring.datasource.url=jdbc:postgresql://localhost:5432/springbootdb`
   * `spring.datasource.username=<username>`
   * `spring.datasource.password=<password>`
7. Install the following linters for IntelliJ:
![michelemelluso.code-beautifier](https://user-images.githubusercontent.com/43054535/55284295-38200100-5363-11e9-86d2-c75e3d6838ed.png)
![java-redhat-linter](https://user-images.githubusercontent.com/5737382/55300810-68b97680-5407-11e9-8ed0-03dc9d53aa12.png)
# Running Locally
1. In IntelliJ, run src/main/java/amazin/Application.java
# Commits
* Commit messages should be [angular-styled](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#-commit-message-guidelines).
* Commits should be atomic when possible, with minimal changes per commit and each commit having one purpose.
# Pull Requests
* All pull requests must be approved by at least 2 other contributors to be merged into master.
* Please add all contributors as reviewers of each pull request so everyone can be aware of the changes being merged into master.
# Deploying to Heroku
* Our master branch is automatically deployed to [Heroku](https://sysc-lab.herokuapp.com/).