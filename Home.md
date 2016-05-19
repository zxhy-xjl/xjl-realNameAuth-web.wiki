Welcome to the xjl-realNameAuth-web wiki!

启动实名注册项目需要配置： <br>
1.要在Tomcat容器中发布一个工作流，首先下载一个activiti工作流包，然后在activiti-5.19.0.2\activiti-5.19.0.2\wars路径下有两个war包，activiti-explorer.war、activiti-rest.war,copy到Tomcat中webapps目录里。然后需要修改两处数据库配置文件,(1)在activiti-explorer.war中WEB-INF目录classes目录下打开db.properties文件修改其中数据库配置文件，(2)在activiti-rest.war中WEB-INF目录classes目录下打开db.properties文件修改其数据库配置文件。<br>

2.数据库地址：<br>
      jdbc.driver=oracle.jdbc.driver.OracleDriver <br>
      jdbc.url=jdbc:oracle:thin:@123.57.4.104:1521:orcl <br>
      jdbc.username=xjlflow <br>
      jdbc.password=xjlflow <br>

3.随后在xjl-workflow项目中com.zxhy.xjl.workflow.impl.ProcessEngineImpl类中修改工作流访问地址，在私有化方法initURI中的baseURI，访问地址改成发布在tomcat中的地址。<br>

4.最后将xjl-realNameAuth-web项目发布在tomcat中，访问即可！
