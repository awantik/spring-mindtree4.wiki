# Introduction

Most of enterprise applications have multiple business logic, but some functionality which is not really business is also part of the system like - logging, transaction, security. These are known as cross-cutting concerns or Aspects.

Old days - Have logger object in business class & use this to log. This pollutes the business code. And, makes logger class tightly coupled to business class. 
AOP internally extends concepts of DI & creates a proxy object consisting of aspect bean & business bean.
* Spring init phase creates a bean of aspect & creates a business bean.
* Auto-wires then & envelop them to class Proxy bean