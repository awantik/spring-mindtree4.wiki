# Introduction
Enterprise applications like finance products, hosting products etc. consist of two parts - business part of it & the other is support part of it like logging, transaction, security etc. The support part is required in all modules. Solution before AOP came, create an instance of logging in business class. 
* Pollute the business logic.
* Make maintenance difficult with growing complexity.

Logger{
  ...
}

CreditCard{
  Logger log;
  ...
}

* What we see in above example is tightly-coupling in CreditCard & Logger. 
* This is what AOP wants to achieve, to cut down the coupling between Business Logic Classes & Aspect Classes.

Another approach, call these cross-cutting features (spans across multiple business logic like logging etc.) as Aspects. Similar to Object oriented programming, here the design depends on Aspects ( Log class, Transaction class ).    


## How does Spring support AOP ?
* It creates beans of Aspect class as well as Business class.
* It creates a proxy object which holds both the beans - aspect bean & business bean.
* Any logging related activity will be done only in Aspect class & not in business class. Thus, keeping business class unpolluted.
 
Note:
* This can be achieved using annotations & XML both

## Dependencies on Maven
                `<dependency>`
			`<groupId>org.aspectj</groupId>`
			`<artifactId>aspectjrt</artifactId>`
			`<version>${aspectj.version}</version>`
			`<scope>runtime</scope>`
		`</dependency>`
		`<dependency>`
			`<groupId>org.aspectj</groupId>`
			`<artifactId>aspectjtools</artifactId>`
			`<version>${aspectj.version}</version>`
		`</dependency>`

## Annotations
###@EnableAspectJAutoProxy
This annotations makes the class capable of creating AspectJ Objects

###@Aspect
This class that will be used cross-cutting to many business classes. This can be security, logging etc. 

## Jargon Alert

### Aspect
Classes of Cross-cutting concerns such as transaction management etc.

### Join Point
Specific point in the application such as method execution, exception handling etc.

### Advice
Actions taken at a particular join point. The Logging/Tx/Security code that needs to execute.

### Pointcut
Criteria if matched, Advice is executed at join point

### Target Object
These are the objects on which advises are applied. As discussed - Business Classes

### AOP Proxy
The proxy object which holds both aspect bean & business bean

### Weaving/Wiring
Linking aspects with Objects

## AOP Advice Types

### @Before
These advises executes before the execution of join point methods 

### @After
These advises executes after the execution of join point methods

### @Around
Most powerful & useful one. This advise surrounds the join point method. You can have a piece of code getting executed before join point function & a piece of code getting executed after.

### @AfterThrowing
This will be executed after throwing exception

After returning advice runs when a matched method execution returns normally. It is declared using the @AfterReturning annotation:

## Complete doc of Point Cut ( criteria )can be found here 
http://docs.spring.io/spring/docs/current/spring-framework-reference/html/aop.html


## How to add AOP to current Project ?
* Add dependencies
* Decide the aspect classes
* Define the Point cuts (criteria)
* Define the Advice
