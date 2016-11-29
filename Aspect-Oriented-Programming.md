# Introduction
Enterprise applications like finance products, hosting products etc consist of two parts - business part of it & the other is support part of it like logging, transaction, security etc. The support part is required in all modules. Solution before AOP came, create an instance of logging in business class. 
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
