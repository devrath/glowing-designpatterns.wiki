![png](https://github.com/devrath/glowing-designpatterns/assets/1456191/15acf4ba-1a7b-4e69-acc2-9a979ed5ac26)

<div align="center">
  
| **``Contents``** |
| ---------------- |
| [`Gangs of Four(GOF) - Definition`](https://github.com/devrath/glowing-designpatterns/wiki/Facade-Design-Pattern#gangs-of-fourgof---definition) |
| [`Visual Representation`](https://github.com/devrath/glowing-designpatterns/wiki/Facade-Design-Pattern#visual-representation) |
| [`Benefits of Facade`](https://github.com/devrath/glowing-designpatterns/wiki/Facade-Design-Pattern#benefits-of-facade) |
| [`Facade use-cases`](https://github.com/devrath/glowing-designpatterns/wiki/Facade-Design-Pattern#facade-use-cases) |
| [`Example`]() |


</div>

## `Gangs of Four(GOF) - Definition`
Facade defines a higher-level interface that makes sub-systems easier to use


## `Visual Representation`
![dev](https://github.com/devrath/glowing-designpatterns/assets/1456191/a034f8f2-2e00-483b-a338-be67cf4c0c2b)
#### `Without Facade`
* We have a collection of sub-systems. The subsystem can be,
  * Collection of classes.
  * Collection of packages.
  * Collection of systems.
* The system of collections can be anything that achieves the higher level business goal.
* Clients are entities that might be interested in the features of subsystems, So they use components that the subsystems provide. 

#### `With Facade`
* We still have the same clients as the subsystem and the clients that communicate with it.
* We have one additional class that is called Facade.
* Clients will talk to that one single class and the `facade` will in turn talk to components of systems.
* So `facade` will proxy the calls of clients to various classes of sub-system.
* `Facade` basically hides the internals of classes of the subsystem as the `clients` are not interested in the workings.
* `Facade` is an abstraction over several components.

## `Benefits of Facade`
* _**It provides a simpler interface for clients that do not need advanced customizations**_: Most of the time, the Client wants to communicate with the subsystem for general scenarios, The interface provides to suffice that, Still a client can communicate to the sub-system directly but it does not have to.
* _**Decouple the client from the implementation details of the sub-systems**_: The client needs the functionality, They do not care how the sub-system is composed, They just want to perform something.
* _**You can even hide the sub-system by making them private**_: This is a way to let the clients not even be aware of the sub-system. Doing so you can `re-arrange`,`de-coupled, and modify the sub-systems without affecting the clients.
 
## `Facade use-cases`
* _**Abstraction of a complex sub-system in a project**_: Accounting software system where there are a bunch of packages and classes that deal with taxes. In such scenarios `we can have a facade` or `several facades` that abstract the functionalities of calculating taxes. The `Facade` will still be proxies and the underlying implementation will still be broken down into individual components that satisfy the `SOLID` design pattern.
* _**Efficient collaboration of project where modules are developed by independent teams**_: Say you have a project where each team is developing individual implementations, `Each team can produce a facade` that the other team can use to communicate with that module.
This way teams do not need to know the internal workings of another module.
* _**Third-party library and frameworks**_: If you are developing some libraries that other people use the facade is useful in this context.
* _**In the context of code refactoring**_: When dealing with `legacy code`, We can have the code enclosed in the facade, and the interface is exposed.


## `Example`

<div align="center">

  <img src="https://github.com/devrath/glowing-designpatterns/assets/1456191/3916f8e3-3733-47a5-b728-3dd5cf763ef1" 
       alt="collection"
       width="350"
       height="700">

</div>

<div align="center">

```kotlin

public interface IkfcBrand {
    void provideFood();
}

public class ChickenBurger implements IkfcBrand {
    @Override
    public void provideFood() {
        System.out.println("ChickenBurger is cooked and provided");
    }
}

public class PopcornChicken implements IkfcBrand{
    @Override
    public void provideFood() {
        System.out.println("PopcornChicken is cooked and provided");
    }
}

public class VegBurger implements IkfcBrand{
    @Override
    public void provideFood() {
        System.out.println("VegBurger is cooked and provided");
    }
}

public interface ZomatoFacade {

    void provideChickenBurger();
    void providePopcornChicken();
    void provideVegBurger();

}


public class ZomatoImpl implements ZomatoFacade{

    private final ChickenBurger chickenBurger;
    private final PopcornChicken popcornChicken;
    private final VegBurger vegBurger;

    public ZomatoImpl(){
        chickenBurger = new ChickenBurger();
        popcornChicken = new PopcornChicken();
        vegBurger = new VegBurger();
    }

    @Override
    public void provideChickenBurger() {
        chickenBurger.provideFood();
    }

    @Override
    public void providePopcornChicken() {
        popcornChicken.provideFood();
    }

    @Override
    public void provideVegBurger() {
        vegBurger.provideFood();
    }

}


fun main(args: Array<String>) {

    val zomatoImpl : ZomatoFacade = ZomatoImpl()

    zomatoImpl.provideVegBurger()
    zomatoImpl.provideChickenBurger()
    zomatoImpl.providePopcornChicken()

}
```