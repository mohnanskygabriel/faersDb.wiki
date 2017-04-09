1. Clone this project into NETBEANS
2. In projects tree find Other Sources/src/main/resources/"<default package>"/hibernate.cfg.xml
3. Edit your connection details for DB: 
* ip:port
* username
* password

I have import time 1 minute without showing sql queries, with showing sql queries about 3 minutes

`<property name="show_sql">true</property>` - show sql queries (false=don't show queries - it's faster)

4. Run com.globallogic.faers.app.MainCLI
