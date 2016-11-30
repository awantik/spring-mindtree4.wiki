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

##Flow in Spring MVC
1. DispatcherServler(DS) receives Http Request.
2. DS finds right controller for processing the request
3. Controller renders the data to the view using InternalViewSolver
4. View is presented to the user.




 
  