![png](https://github.com/devrath/glowing-designpatterns/assets/1456191/15acf4ba-1a7b-4e69-acc2-9a979ed5ac26)

<div align="center">
  
| **``Contents``** |
| ---------------- |
| [`Gangs of Four(GOF) - Definition`](https://github.com/devrath/glowing-designpatterns/wiki/Facade-Design-Pattern#gangs-of-fourgof---definition) |
| [`Visual Representation`](https://github.com/devrath/glowing-designpatterns/wiki/Facade-Design-Pattern#visual-representation) |
| [`Benefits of Facade`]() |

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

