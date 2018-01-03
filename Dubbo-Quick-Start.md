*  #####  cd https://github.com/yu199195/happylifeplat-tcc/tree/master/happylifeplat-tcc-demo

*  #####  Modifiy application.yml on Indicator Item  And Modifiy you jdbc url 

  ```yml
  spring:
    datasource:
        driver-class-name:  com.mysql.jdbc.Driver
        url: jdbc:mysql://192.168.1.68:3306/tcc_account?useUnicode=true&characterEncoding=utf8
        username: xiaoyu
        password: Wgj@555888
   ```

*  #####  Modifiy applicationContext.xml on Indicator Item And choose repositorySupport and modifiy it

     * ### If you use database compensation , You have to create a new database 。 for example：tcc
   
    ```xml
    
     <context:component-scan base-package="com.happylifeplat.tcc.*"/>
     <aop:aspectj-autoproxy expose-proxy="true"/>
     <bean id="tccTransactionBootstrap" class="com.happylifeplat.tcc.core.bootstrap.TccTransactionBootstrap">
      <property name="serializer" value="kryo"/>
      <property name="coordinatorQueueMax" value="5000"/>
      <property name="coordinatorThreadMax" value="8"/>
      <property name="recoverDelayTime" value="120"/>
      <property name="retryMax" value="30"/>
      <property name="rejectPolicy" value="Abort"/>
      <property name="blockingQueueType" value="Linked"/>
      <property name="scheduledDelay" value="120"/>
      <property name="scheduledThreadMax" value="4"/>
      <property name="repositorySupport" value="db"/>
      <property name="tccDbConfig">
          <bean class="com.happylifeplat.tcc.common.config.TccDbConfig">
              <property name="url"
                        value="jdbc:mysql://192.168.1.68:3306/tcc?useUnicode=true&amp;characterEncoding=utf8"/>
              <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
              <property name="password" value="Wgj@555888"/>
              <property name="username" value="xiaoyu"/>
          </bean>
      </property>
    </bean>
     ```

* #####  Modifiy spring-dubbo.xml on Indicator Item And  modifiy zookeeper url
   
    ```xml
  <dubbo:application name="account-service"/>

  <dubbo:registry protocol="zookeeper" address="192.168.1.148:2181"/>

  <dubbo:protocol accesslog="true" name="dubbo" port="20888"/>

  <dubbo:service interface="com.github.myth.demo.dubbo.account.api.service.AccountService"
                 ref="accountService"/>
   ```
*  #####  run  DubboTccAccountApplication.java

*  #####  run  DubboTccInventoryApplication.java

*  #####  run  DubboTccOrderApplication.java  

*  ####  http://127.0.0.1:8083/swagger-ui.html