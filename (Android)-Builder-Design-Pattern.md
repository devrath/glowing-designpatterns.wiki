## General reference scenario Scenario

* Consider a scenario where you have gone for a brunch in a hotel. 
* In the hotel there are many items on the table kept so you can take them one by one.
* Now as you travel one by one on each item some you want and add it to your plate to eat and others you don't add and ignore but you could have added it if you wanted it. 
* Meaning to say is adding somethings are optional and not compulsory.
* In the end once the items on the plate are ready, we start to eat the food.

---> Thus, the Builder pattern simplifies the process of creating objects and we choose the properties that we apply for an object and finally build the object!. A different set of choices will result in a different object.
 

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