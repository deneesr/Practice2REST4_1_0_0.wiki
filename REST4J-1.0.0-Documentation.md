Introduction
REST4J framework provides configuration model for Java-based enterprise applications. REST4J allows connect any amount of controllers to web-application without servlets issues. 
REST4J Integration
Framework integration is provided by include REST4J servlet into projects web.xml and added configuration xml file. This configuration xml file shoul be in WEB-INF/config directory and should be called configuration.xml.
Your folder will look like this:

![](https://cloclo19.datacloudmail.ru/view/1_IMPORTANT_LINK_GITHUB/1_0_0.png?etag=639BD77170184EC735B8BEB50F02DFFA52E5A6F4&x-email=deneesr%40mail.ru)
 
Your xml file configuration will look like this:
<controllers>
 <controller className="ExampleClass" classPackage="com.test.ExampleClass">
 <rest path="/getExample" action="GET">
 <method name="exampleMethod">
 </method>
 </rest>

 <rest path="/postExample" action="POST">
 <method name="anotherExampleMethod">
 </method>
 </rest>
 </controller>
</controllers>
Also you need add to web.xml servlet and listener. Your web.xml file will look like this: 
`<web-app>`

  `<listener>`

       `<listener-class>ua.com.as.configuration.StartupListener</listener-class>`

 `</listener>`

 `<servlet>`

     `<servlet-name>dispatcherServlet</servlet-name>`

     `<servlet-class>ua.com.as.servlet.DispatcherServlet</servlet-class>`

 `</servlet>`

 `<servlet-mapping>`

     `<servlet-name>dispatcherServlet</servlet-name>`

     `<url-pattern>/*</url-pattern>`

 `</servlet-mapping>`

`</web-app>`

That's all.

