![usb-charger-adapter-mobile-power-charger-smartphone-banner-blue-background-flat-lay-top-view-copy-space-photo_526934-3056](https://github.com/devrath/glowing-designpatterns/assets/1456191/994e940c-8bb8-46b7-a1fa-217b09141f93)

<div align="center">
  
| **``Contents``** |
| ------------ |
| [Gangs of Four(GOF) - Definition](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Adapter-Design-Pattern#gangs-of-fourgof---definition) |
| [General reference scenario](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Adapter-Design-Pattern#general-reference-scenario) |
| [Examples in Android](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Adapter-Design-Pattern#examples-in-android) |
| [Programming Example](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Adapter-Design-Pattern#programming-example) |

</div>

## `Gangs of Four(GOF) - Definition`
Provides an interface between two unrelated entities so that they can work together.

## `General reference scenario`
* Consider there is a new device we want to connect to our `computer` via `Bluetooth`
* `Computer` has a `Bluetooth` device which connects to external devices via `Bluetooth
* The software of the new device that has to be connected to the computer is different.
* Similarly the software of the computer Bluetooth is different.
* Our goal is to link them but both are different and can't be linked directly.
* We use the adapter pattern to solve this problem.

## `Examples in Android`

<div align="center">
  
![Untitled Diagram drawio](https://github.com/devrath/glowing-designpatterns/assets/1456191/68d7d484-ba97-40f9-ac06-72c30c798ee2)

</div>

* One good example in Android programming is the usage of an adapter in populating the list.
* There will be a data source in the `activity/fragment` and we need to display it in a certain way in the list.
* The adapter will form a mediation between the data source and how it should be displayed.

## `Programming Example`
