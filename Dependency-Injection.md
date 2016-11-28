## Annotations

### @Configuration
The class having this annotation is capable of providing bean creation functionality ( define functions to create beans )

### @Bean
The function above which this annotation is present is called by Spring to create beans.

Spring provides 'ApplicationContext', which is the interface using which driver can ask spring to provide beans.This interface is provided in spring-context.jar.

There are 5 implementations of Application Context
* AnnotationConfigApplicationContext - It takes configuration class as input. And, using this spring create beans
* XMLConfigApplicationContext - It takes beans.xml. Using bean definitions present in xml file, spring create beans.

When application is loaded, spring container is created. And, all the beans mentioned in xml or config files get allocated.

## Bean Creation
* As long as only one bean of same class, no confusion in case of getBean. For more than one beans, it creates confusion & thus crashes.
* For more than one bean of same type, getBean using name.

## Scope
* By default, each bean is singleton. This means, whenever we do a getBean(), it returns ref to same bean which got created during container initialization.
           `Bata b = appCtxt.getBean(Bata.class);
	    Bata b2 = appCtxt.getBean(Bata.class);`
 Same reference is returned in b & b2.

* You can have scope as prototype. What this does is - whenever you do a getBean an object is created. So, no object is created during init in case scope of bean is 'prototype'. Every time we call getBean, an object is created. 


ShoeShowRoom is dependent on Shoe. And, Shoe object creation/maintenance is now responsibility of ShoeShowRoom.
'ShoeShowRoom ssr = new ShoeShowRoom();
 ssr.s1 = new Bata();'
  
What spring offers is - objects created by spring framework. And, does wiring among beans.  
 
## @Autowired
This tells spring framework to wire/connect beans. Wiring beans means - associating two objects, one dependent on another.
Two types of Autowiring -
* By Type - If no confusion (one bean of one type), connects dependent beans
* By Name - 

 
 
