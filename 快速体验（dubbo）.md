### 快速体检，运行[dubbo-demo](https://github.com/yu199195/happylifeplat-tcc/tree/master/happylifeplat-tcc-demo/happylifeplat-tcc-demo-dubbo)（ 使用者JDK必须为1.8）

* 执行工程文件sql文件夹下的[tcc-demo.sql](https://github.com/yu199195/happylifeplat-tcc/blob/master/happylifeplat-tcc-demo/sql/tcc-demo.sql)

* 在每个工程下的更改application.yml 中数据库连接(host，用户名，密码等)

* 在每个工程下 更改applicationContext.xml中的tccDbConfig 数据库连接(host，用户名，密码等)，单独创建一个数据库来存储，比如tcc库

* 在每工程下的spring-dubbo.xml 中配置您的zookeeper注册中心

* 依次启动account模块，inventory模块 ,order模块（运行springboot的启动类中的main方法）

* 访问http://localhost:8083/swagger-ui.html 进入体验体验dubbo的分布式事务。