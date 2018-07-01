# 针对Tomcat中的数据源加密方式
说明: 可使用alibaba druid连接池自身携带的加密功能。
使用步骤：
1. 修改tomcat中的JNDI数据源配置
在Tomcat使用JNDI配置DruidDataSource，在<TOMCAT_HOME>/conf/context.xml中，在中加入如下配置：
```
<Resource
      name="jdbc/druid-test"
      factory="com.alibaba.druid.pool.DruidDataSourceFactory"
      auth="Container"
      type="javax.sql.DataSource"

      maxActive="100"
      maxIdle="30"
      maxWait="10000"
      url="jdbc:mysql:xxxxxx"
      />
```
前半部分是基本信息，不能少的，后半部分是连接池的参数，具体参数看这里，大多数情况driverClassName可以自动识别的
2. 利用druid自身工具类对密码进行加密
在命令行中执行如下命令：
```
java -cp druid-1.0.16.jar com.alibaba.druid.filter.config.ConfigTools you_password
```
输出:

```
privateKey:MIIBVgIBADANBgkqhkiG9w0BAQEFAASCAUAwggE8AgEAAkEA6+4avFnQKP+O7bu5YnxWoOZjv3no4aFV558HTPDoXs6EGD0HP7RzzhGPOKmpLQ1BbA5viSht+aDdaxXp6SvtMQIDAQABAkAeQt4fBo4SlCTrDUcMANLDtIlax/I87oqsONOg5M2JS0jNSbZuAXDv7/YEGEtMKuIESBZh7pvVG8FV531/fyOZAiEA+POkE+QwVbUfGyeugR6IGvnt4yeOwkC3bUoATScsN98CIQDynBXC8YngDNwZ62QPX+ONpqCel6g8NO9VKC+ETaS87wIhAKRouxZL38PqfqV/WlZ5ZGd0YS9gA360IK8zbOmHEkO/AiEAsES3iuvzQNYXFL3x9Tm2GzT1fkSx9wx+12BbJcVD7AECIQCD3Tv9S+AgRhQoNcuaSDNluVrL/B/wOmJRLqaOVJLQGg==
publicKey:MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAOvuGrxZ0Cj/ju27uWJ8VqDmY7956OGhVeefB0zw6F7OhBg9Bz+0c84RjzipqS0NQWwOb4kobfmg3WsV6ekr7TECAwEAAQ==
password:PNak4Yui0+2Ft6JSoKBsgNPl+A033rdLhFw+L0np1o+HDRrCo9VkCuiiXviEMYwUgpHZUFxb2FpE0YmSguuRww==
```
输入你的数据库密码，输出的是加密后的结果。

3. 接下来配置或者修改你的数据源，提示Druid数据源需要对数据库密码进行解密。

```
    <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource"
         init-method="init" destroy-method="close">
         <property name="url" value="jdbc:derby:memory:spring-test;create=true" />
         <property name="username" value="sa" />
         <property name="password" value="${password}" />
         <property name="filters" value="config" />
         <property name="connectionProperties" value="config.decrypt=true;config.decrypt.key=${publickey}" />
    </bean>
```

4. 配置参数，让ConfigFilter解密密码
有三种方式配置：
    1. 可以在配置文件my.properties中指定config.decrypt=true
    2. 也可以在DruidDataSource的ConnectionProperties中指定config.decrypt=true
    3. 也可以在jvm启动参数中指定-Ddruid.config.decrypt=true

NOTE: 当然public key等也可以放在远程服务器的文件中或者本地系统中。
1. 配置文件从本地文件系统中读取
```
 <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource"
     init-method="init" destroy-method="close">
     <property name="filters" value="config" />
     <property name="connectionProperties" value="config.file=file:///home/admin/druid-pool.properties" />
 </bean>
```
2. 配置文件从远程http服务器中读取
```
 <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource"
      init-method="init" destroy-method="close">
      <property name="filters" value="config" />
      <property name="connectionProperties" value="config.file=http://127.0.0.1/druid-pool.properties" />
  </bean>
```
这种配置方式，使得一个应用集群中，多个实例可以从同一个地方读取配置，集中配置，集中修改，部署更简单。
