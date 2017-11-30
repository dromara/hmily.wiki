### 快速体检，运行[springcloud-demo](https://github.com/yu199195/happylifeplat-tcc/tree/master/happylifeplat-tcc-demo/happylifeplat-tcc-demo-springcloud)（ 使用者JDK必须为1.8）

* 执行工程文件sql文件夹下的[tcc-demo.sql](https://github.com/yu199195/happylifeplat-tcc/blob/master/happylifeplat-tcc-demo/sql/tcc-demo.sql)

* 在每个工程下的更改application.yml 中数据库连接(host，用户名，密码等)

* 在每个工程下 更改applicationContext.xml中的tccDbConfig 数据库连接(host，用户名，密码等)，推荐：创建一个单独的数据库来存储 比如tcc库

* 启动springcloud-eureka项目

* 依次启动account模块，inventory模块 ,order模块（运行springboot的启动类中的main方法）

* 访问http://localhost:8884/swagger-ui.html 进入体验Springcloud分布式事务。
