# MySQL Optimization

### Locking Mechanism

### 1. Optimistic Locking
Optimistic locking assumes that multiple transactions can complete without affecting each other, and that therefore transactions can proceed without locking the data resources that they affect. Before committing, each transaction verifies that no other transaction has modified its data. If the check reveals conflicting modifications, the committing transaction rolls back[1].

When your application uses long transactions or conversations that span several database transactions, you can store versioning data, so that if the same entity is updated by two conversations, the last to commit changes is informed of the conflict, and does not override the other conversation's work. This approach guarantees some isolation, but scales well and works particularly well in Read-Often Write-Sometimes situations.
Hibernate provides two different mechanisms for storing versioning information, a dedicated version number or a timestamp.

* **Version number** : The version number mechanism for optimistic locking is provided through a @Version annotation.
  ````
@Version
    @Column(name="OPTLOCK")
    public Integer getVersion() { ... }
  ````
The version column can be any kind of type, as long as you define and implement the appropriate UserVersionType.

Your application is forbidden from altering the version number set by Hibernate. To artificially increase the version number, see the documentation for properties **LockModeType.OPTIMISTIC_FORCE_INCREMENT** or **LockModeType.PESSIMISTIC_FORCE_INCREMENTcheck** in the Hibernate Entity Manager reference documentation.

* **Timestamp**
Timestamps are a less reliable way of optimistic locking than version numbers, but can be used by applications for other purposes as well. Timestamping is automatically used if you the @Version annotation on a Date or Calendar.
````
@Entity
public class Flight implements Serializable {

    @Version
    public Date getLastUpdate() { ... }
} ````

## Pessimistic Locking
Typically, you only need to specify an isolation level for the JDBC connections and let the database handle locking issues. If you do need to obtain exclusive pessimistic locks or re-obtain locks at the start of a new transaction, Hibernate gives you the tools you need.

### The LockMode class The LockMode class defines the different lock levels that Hibernate can acquire.
* **LockMode.WRITE**	acquired automatically when Hibernate updates or inserts a row.
* **LockMode.UPGRADE**	acquired upon explicit user request using SELECT ... FOR UPDATE on databases which support that syntax.
* **LockMode.UPGRADE_NOWAIT**	acquired upon explicit user request using a SELECT ... FOR UPDATE NOWAIT in Oracle.
* **LockMode.READ**	acquired automatically when Hibernate reads data under Repeatable Read or Serializable isolation level. It can be re-acquired by explicit user request.
* **LockMode.NONE**	The absence of a lock. All objects switch to this lock mode at the end of a Transaction. Objects associated with the session via a call to update() or saveOrUpdate() also start out in this lock mode.

The explicit user request mentioned above occurs as a consequence of any of the following actions:

* A call to Session.load(), specifying a LockMode.
* A call to Session.lock().
* A call to Query.setLockMode().

Reference
https://vladmihalcea.com/preventing-lost-updates-in-long-conversations/
http://docs.jboss.org/hibernate/orm/4.0/devguide/en-US/html/ch05.html
