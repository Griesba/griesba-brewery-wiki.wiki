Welcome to the griesba-brewery-wiki wiki!


Hikari MySQL configuration:
https://github.com/brettwooldridge/HikariCP/wiki/FAQ

HikariCP Help to decide the number of configuration pool coonection to MySQL database. It's important not to reach the maximum number of connection to avoid memory leak on database server. 

### JMS
	JMS is transactional: in case of exception in client and message received is not confirmed, the message will be re-queued.

	- running ActiveMQ docker image. Instruction in page: https://github.com/vromero/activemq-artemis-docker

	* run command <docker run -it --rm -p 8161:8161 -p 61616:61616 vromero/activemq-artemis>
	* remove -rm attribute if you want to keep the container after the run.
	* once the container is up, connect to using docker-machine ip and creation port. On window 192.168.99.102:8186 (to get ip run <docker-machine ip> command). To connect with browser, use the same technique eg: http://192.168.99.103:8161/
	* login and password are in the activemq-artemis-docker github page (artemis / simetraehcapa)

### ACID
***ACID*** is a set of properties of database transactions that is intended to guarantee data validity despite errors, power failures and other mishaps. The caracteristics of these four properties are defined as follow :  
  ***Atomicity***: All operation are completed successfully or database is returned to previous state  
  ***Consistency***: Operation do not violate system integrity constraints  
  ***Isolation***: Results are independent of concurrent transaction  
  ***Duratbility***: Results are made persistent in case of system failure

### SAGA
***SAGA*** it is a mechanism to implement transactions that span several service. Saga is a set of local transaction.  
Saga not only prescribe series of necessary step, it also maintain system integrity.  
SAGA are ACD  
 Atomicity: all transaction are executed or compensated   
Consistency:  
&nbsp;&nbsp;&nbsp; referential integrity within a service by local database,  
&nbsp;&nbsp;&nbsp; referential integrity across service by application  
Durability: persisted by database of each service  

API gateway pattern  
  Put in place a single entry point to you application. Hide the architecture complexity. Simple for client to use.
  Zuul: open source develoer oriented gateway. zuul1 (outdated) and Zuul2 
  Reactive Gateway: non blocking gateway, 
Spring cloud Gateway replace Zuul1 and help us maintains technology platform agnostic.
