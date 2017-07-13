1. Export H2's data to an sql file
* Download an H2 jar at [h2-1.4.188.jar](http://central.maven.org/maven2/com/h2database/h2/1.4.188/h2-1.4.188.jar)
* Open H2 console by executing 
`java -jar  h2-1.4.188.jar`
* H2 web console should open in a browser window. 
* Provide the following information
* * JDBC URL: path to your account_iztool db file. (Ex: jdbc:h2:~/Desktop/release/account_iztool) 
* * username: sa
* * Password: <BLANK>
* Click Connect 
* Execute the following in the script panel. This will export the data to your desire location
`SCRIPT TO '/Path/To/account_iz.sql’`
* Open the account_iz.sql file and remove everything but the insert statements
* Rename the tables names 
* * PUBLIC.ACCOUNT -> Account
* * PUBLIC.ACCOUNTPASSWORDRESET -> AccountPasswordReset
* * PUBLIC.USERS -> users
* * PUBLIC.AUTHORITIES -> authorities
* * PUBLIC.TRANSPORTCONFIG -> TransportConfig
* Save your file 

2. Create mysql DB and tables 
* Open a mysql terminal 
* Execute the sql script at 
https://github.com/haffo/hit-iz-tool/blob/master/hit-iz-web/src/main/resources/account_iztool.sql
* Set the current db tp account_iztool 

`use account_iztool;`

* Load the data 
Execute your account_iz.sql

* Set hibernate_sequence

`insert into hibernate_sequence(next_val) values(200); `