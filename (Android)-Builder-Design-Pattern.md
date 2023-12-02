<div align="center">
  
| **``Contents``** |
| ------------ |
| [Gangs of Four(GOF) - Definition](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Builder-Design-Pattern#gangs-of-fourgof---definition) |
| [General reference scenario](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Builder-Design-Pattern#general-reference-scenario) |
| [In the context of programming](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Builder-Design-Pattern#in-the-context-of-programming) |
| [Examples in Android](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Builder-Design-Pattern#examples-in-android) |
| [Programming example](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Builder-Design-Pattern#programming-example) |

</div>


## `Gangs of Four(GOF) - Definition`
Separating the construction of the object from its representation.


## `General reference scenario`
![Chinese-Buffet-Songoku-Shinagawa-Prince-Hotel-tokyo_170404_1](https://github.com/devrath/glowing-designpatterns/assets/1456191/a89f82ce-7769-41ed-b00d-e6fccb23f468)

* Consider a scenario where you have gone for brunch in a hotel 🏨  
* In the hotel there are many items on the table so you can take them one by one.
* Now as you travel 🗺️ one by one on each item some you want and add it to your plate to eat and others you don't add and ignore but you could have added it if you wanted it. 
* Meaning to say that adding something is optional and not compulsory.
* In the end once the items on the plate are ready, we start to eat the food.

## `In the context of programming`: 
Thus, the Builder pattern simplifies the process of creating objects and we choose the properties that we apply for an object and finally build the object. A different set of choices will result in a different object.
 
## `Examples in Android`
#### Example 1:-> Used in building the alert dialog
```kotlin
AlertDialog.Builder(this)
  .setTitle("Add food type - 1")
  .setMessage("Add food type - 2")
  .setNegativeButton("No thanks") { dialogInterface, i ->
    // "No thanks" action
  }
  .setPositiveButton("OK") { dialogInterface, i ->
    // "OK" action
  }
  .show()
```
#### Example 1:-> Used in building the Retrofit object
```kotlin
Retrofit.Builder()
.baseUrl("https://api.example.com/")
.addConverterFactory(GsonConverterFactory.create())
.build()
```

## `Programming example`


