# Introduction
 * Spring Framework provides an abstraction for transaction management. It's functionalities are
 * Various transaction API's supported by Spring - Java Transaction APIs, JDBC, Hibernate, Java Data Objects, JPA etc. Tx  programming is same across all.
 * Supports Declarative Tx. Mgmt.It very less pollutes business code.   
 * Simpler API's compared to JTA
 * Awesome integration with Spring's data access abstractions.

#  Advantages of Spring Framework's Tx. Model
Two common choices of Tx. Mgmt. - Global Tx. & Local Tx.
 *  Global Transaction - Enables to work with multiple transactional resources like db or message queues. Done using JTA, which was very cumbersome.
 *  Local Transaction - Resource specific like JDBC. But, this cannot access multiple transactional resources. Most of the transaction will be local.
 *  Spring provides consistent programming model for both the above transaction.

# Code Understanding of Spring Transaction  
 *  Transaction Strategy defined in `org.springframework.transaction.PlatformTransactionmanager` interface. This is primary service provider interface (SPI)
    Functions in this - getTransaction(TransactionDefination), commit, rollback. 
 *  Any bean which wants to manage tx. can implement this interface. Spring Framework IoC container contains all beans.
 *  getTransaction - returns TransactionStatus object. Can be a new Tx or existing one. 
 *  TransactionDefination 
           - Isolation : How isolated this tx. is from other tx.
           - Propagation : Usually, all code executed in tx. scope will return in tx. Suspend existing tx and new tx. can be created.
           - Timeout: How long the tx. can be carried out
           - Read-only status : Tx. code on reads data & doesn't modify anything.  

# Synchronizing resources with transactions
 * To synchronize transaction, you need transactional managers - for JDBC DataSource, DataSourceTransactionalManager. For Hibernate Sessionfactory, it would be HibernateTransactionManager  


# Declarative transaction management
 * Least impact in application code, thus non-invasive.  
 
    


