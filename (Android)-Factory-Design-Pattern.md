![industries-banner](https://github.com/devrath/glowing-designpatterns/assets/1456191/b0b983cf-cd6b-4697-87f0-7292e5d43cee)

<div align="center">
  
| **``Contents``** |
| ------------ |
| [Gangs of Four(GOF) - Definition](https://github.com/devrath/glowing-designpatterns/wiki/(Android)-Factory-Design-Pattern#gangs-of-fourgof---definition) |
| [General reference scenario]() |
| [In the context of programming]() |
| [Examples in Android]() |
| [Programming example]() |
| [Programming example observation]() |

</div>


## `Gangs of Four(GOF) - Definition`
This design pattern takes the responsibility of instantiating the object from the existing class to the factory class.

## `General reference scenario`









## `Defining the factory design pattern`
* As the name suggests, this pattern takes care of the logic involved in creating the object.
* It takes input and based on the input the object is created or instantiated.
* It comes in handy when we are dealing with many common object types.

```kotlin
// -> This is the basic interface of all the hosting plan types
interface HostingPackageInterface {
  fun getServices(): List<String>
}

// -> These are the types of plans
enum class HostingPackageType {
  STANDARD,
  PREMIUM
}

// -> This is a concrete implementation of STANDARD type
class StandardHostingPackage : HostingPackageInterface {
  override fun getServices(): List<String> {
    return ...
  }
}

// -> This is a concrete implementation of PREMIUM type
class PremiumHostingPackage : HostingPackageInterface {
  override fun getServices(): List<String> {
    return ...
  }
}

// -> This is a factory class takes care of creating the object and encapsulating the creatin logic of each type
object HostingPackageFactory {
  // -> Based on certain input certain concrete implementation is returned for each plan.
  fun getHostingFrom(type: HostingPackageType): HostingPackageInterface {
    return when (type) {
      HostingPackageType.STANDARD -> {
        StandardHostingPackage()
      }
      HostingPackageType.PREMIUM -> {
        PremiumHostingPackage()
      }
    }
  }
}

```
* Usage
```kotlin
val standardPackage = HostingPackageFactory.getHostingFrom(HostingPackageType.STANDARD)
```
* It helps in keeping all the creation of objects in place

## `Things to keep in mind for creation logic`
* If lot of objects types are involved, the factory class itself might become bloated and hard to test since one class itself is responsible for all the creation part.
