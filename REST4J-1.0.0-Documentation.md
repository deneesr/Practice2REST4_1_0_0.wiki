# Introduction
REST4J framework provides configuration model for Java-based enterprise applications. REST4J allows connect any amount of controllers to web-application without servlets issues. 
# REST4J Integration
Framework integration is provided by include REST4J servlet into projects web.xml and added configuration xml file. This configuration xml file shoul be in WEB-INF/config directory and should be called configuration.xml.
Your folder will look like this:

![](https://drive.google.com/file/d/0B8-f3rQrRUJSVW40LTNJVHZfaUE/view?usp=sharing)
 
Your xml file configuration will look like this:

`<controllers>`

    `<controller className="ControllerTestClass" classPackage="ua.com.as.service.ControllerClassTest">`

        `<rest path="/getTest" action="GET">`

            `<method name="getTest">`

            `</method>`

        `</rest>`

        `<rest path="/postTest" action="POST">`

            `<method name="postTest">`

            `</method>`

        `</rest>`

    `</controller>`

`</controllers>`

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

