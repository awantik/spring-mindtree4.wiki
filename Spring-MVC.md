##Introduction
Spring Web MVC framework is extensively popular among enterprises for web development. Examples are - Urbanpro, Many enterprise application. It is designed around DispatcherServlet ( Front Controller )

###DispatcherServlet/FrontController
Http Request coming from client is received at DispatcherServlet. This guy finds suitable controller to process the request.

###Controller ( Many Controllers can be there )
It accesses the database ( models ) & does data processing. And, renders data to views.

###Views or Web pages
They display the information received from controllers

###Models
The data storage & ORM

##Spring MVC Project Development

###Steps
* Create a Dynamic Web Project
* Convert into maven project
* Add the following dependencies in pom.xml

`<dependency>`
    `<groupId>org.springframework</groupId>`
    `<artifactId>spring-webmvc</artifactId>`
    `<version>4.3.2.RELEASE</version>`
`</dependency>`
  `<!-- https://mvnrepository.com/artifact/org.springframework/spring-beans -->`
`<dependency>`
    `<groupId>org.springframework</groupId>`
    `<artifactId>spring-beans</artifactId>`
    `<version>4.3.2.RELEASE</version>`
`</dependency>`
`<!-- https://mvnrepository.com/artifact/org.springframework/spring-context -->`
`<dependency>`
    `<groupId>org.springframework</groupId>`
    `<artifactId>spring-context</artifactId>`
    `<version>4.3.2.RELEASE</version>`
`</dependency>`
`<!-- https://mvnrepository.com/artifact/jstl/jstl -->`
`<dependency>`
    `<groupId>jstl</groupId>`
    `<artifactId>jstl</artifactId>`
    `<version>1.2</version>`
`</dependency>`
`<!-- Apache Commons FileUpload --> `
`<dependency>`
	`<groupId>commons-fileupload</groupId>`
	`<artifactId>commons-fileupload</artifactId>`
	`<version>1.3.1</version>`
`</dependency>`
`<!-- Apache Commons IO --> `
`<dependency>`
	`<groupId>commons-io</groupId>`
	`<artifactId>commons-io</artifactId>`
	`<version>2.4</version>`
`</dependency>`

* Do the following changes in web.xml
  - Configure DispatcherServlet. The following things are needed to do this -
    Create dispatcher servlet with name dispatcher.Dispatcher class is provided by Spring framework.
    Provide configuration to dispatcher servlet. In XML everything is case sensitive
       ` <servlet>`
		`<servlet-name>dispatcher</servlet-name>`
		`<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>`
		`<init-param>`
			`<param-name>contextConfigLocation</param-name>`
			`<param-value>/WEB-INF/spring-mvc-demo-servlet.xml</param-value>`
		`</init-param>`
		`<load-on-startup>1</load-on-startup>`
	 `</servlet>`
  - Servlet Mapping. Map the URL for which this DispatcherServlet can process data.
         `<servlet-mapping>`
		`<servlet-name>dispatcher</servlet-name>`
		`<url-pattern>/</url-pattern>`
	`</servlet-mapping>`

* DispatcherServlet Configuration File
  1. To enable Dispatcher Servlet to find controllers add this
     <context:component-scan base-package="com.skillspeed" />
  2. Enable InternalViewResolver so that DispatcherServlet can find views.
  3. Integrate Static Resources like images/css/js etc.
  4. Max size of upload file
  5. Tell Spring that you are doing annotation based SpringMVC
     
##Flow in Spring MVC
1. DispatcherServler(DS) receives Http Request.
2. DS finds right controller for processing the request using the @RequestMapping
3. Controller renders the data to the view using InternalViewSolver
4. View is presented to the user.

##Annotations
###@Controller
A class annotated with this is capable of processing http request. 

###@RequestMapping
Maps a particular request to class or maps a request to function.

###ModelAndView
Controller class functions can return ModelAndView objects, these objects are capable of holding model information & view name.

When Spring boots up, it creates beans of all classes annotated with @Controller

###@RequestParam
URL parameters are received with this.

Mapping from view name to view is done by InternalViewResolver based on the configuration of DispatcherServlet 
 
###@ModelAttribute & ModelForms
 
  