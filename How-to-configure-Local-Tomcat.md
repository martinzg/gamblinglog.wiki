[Download Instructions](https://failiem.lv/u/v5gk5p86)

## 1. Configure Local Tomcat in IntelliJ:

 




## 2. Adjust "server.xml" file for local tomcat:

`<Realm className="org.apache.catalina.realm.JDBCRealm"
driverName="com.mysql.jdbc.Driver"
connectionURL="jdbc:mysql://localhost:3306/java2_test"
connectionName="martinzg" connectionPassword="x9941naf"
userTable="users" userNameCol="Email" userCredCol="Password"
userRoleTable="user_roles" roleNameCol="RoleName"/>`


_!!! Use your DB connection Credentials _

## 3. Copy MySql JDBC driver  JAR in tomcat/lib folder:


## 4. In IntelliJ – for changes to be applied:

### 1. Deploy:
 
### 2. Run Local Tomcat:
 
### 3. From now use url e.g. ‘http://localhost:8080/login’ (without java2)
