_How to start doing dependency injection with Jspare._
### Getting Started
With dependency injection, objects accept dependencies in their constructors. To construct an object, you first build its dependencies. But to build each dependency, you need _its_ dependencies, and so on. So when you build an object, you really need to build an *ApplicationContext*. 

To illustrate, we'll start the `BillingService` class that accepts its dependent interfaces `CreditCardProcessor` and `TransactionLog` in its constructor. To make it explicit that the `BillingService` constructor is invoked by Jspare, we add the `@Inject` annotation:
```java
class BillingService {
  private final CreditCardProcessor processor;
  private final TransactionLog transactionLog;

  @Inject
  BillingService(CreditCardProcessor processor, 
      TransactionLog transactionLog) {
    this.processor = processor;
    this.transactionLog = transactionLog;
  }

  public Receipt chargeOrder(PizzaOrder order, CreditCard creditCard) {
    ...
  }
}
```
We want to build a `BillingService` using `PaypalCreditCardProcessor` and `DatabaseTransactionLog`. Jspare uses *bindings* to map types to their implementations. A *module* is a collection of bindings specified using fluent, English-like method calls:
```java
public class BillingModule extends AbstractModule {
  @Override 
  protected void load() {

     /*
      * This tells Environemnt that whenever it sees a dependency on a TransactionLog,
      * it should satisfy the dependency using a DatabaseTransactionLog.
      */
    Environment.registry(
      Bind.create(TransactionLog.class)
          .to(DatabaseTransactionLog.class)
    );
     /*
      * Similarly, this binding tells Environemnt that when CreditCardProcessor is used in
      * a dependency, that should be satisfied with a PaypalCreditCardProcessor.
      */
    Environment.registry(
      Bind.create(CreditCardProcessor.class)
          .to(PaypalCreditCardProcessor.class)
    );
  }
}
```
The modules are the building blocks of an *injector*, which is Jspare's object-graph builder. First we create the injector, and then we can use that to build the `BillingService`:
```java

@Modules(BillingModule.class)
class MyApp extends Application {

 public static void main(String[] args) {
    Application.run(MyApp.class);
  }

  @Override
  public void start(){
    /*
     * Or, now that we've got the injector, we can build objects.
     */
    BillingService billingService = Environment.my(BillingService.class);
    ...
  }
}
```
By building the billingService, we've constructed a small application context using Jspare Framewor. The application context contains the billing service and its dependent credit card processor and transaction log.