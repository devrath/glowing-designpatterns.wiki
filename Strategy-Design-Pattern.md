![95223942-77cc-4afc-9451-698a2b5e1f79-jumbo21x9_militarystrategyjpeg](https://github.com/devrath/glowing-designpatterns/assets/1456191/fcc1b58b-9545-4770-a20d-12a28c1e6f3a)

<div align="center">
  
| **``Contents``** |
| ------------ |
| [`Gangs of Four(GOF) - Definition`](https://github.com/devrath/glowing-designpatterns/wiki/Singleton-Design-Pattern#gangs-of-fourgof---definition) |
| [`Our - Definition`](https://github.com/devrath/glowing-designpatterns/wiki/Strategy-Design-Pattern#our---definition) |
| [`Understanding from the below example`](https://github.com/devrath/glowing-designpatterns/wiki/Strategy-Design-Pattern#understanding-from-the-below-example) |
| [`Examples`](https://github.com/devrath/glowing-designpatterns/wiki/Strategy-Design-Pattern#examples) |

</div>

# Gangs of Four(GOF) - Definition
Allows you to define a family of algorithms, encapsulate each one of them, and make them interchangeable

# Our - Definition
* It allows the behavior of an object to be selected at runtime.
* we can define a group of algorithms and apply them at runtime for a certain strategy. 
* Strategy pattern is useful when we have multiple algorithms for specific tasks and we want our application to be flexible to choose any of the algorithms at runtime for specific tasks.

# Understanding from the below example
* See there are 4 algorithms. 2 algorithms from `compression` and 2 more algorithms from `filtering`.
* We applied the `image handling strategy` that consists of compression and filtering.


***
# `Examples`
* **`UseCases`**
  * `Image Handling`  
    * [`UseCase Representation`](https://github.com/devrath/glowing-designpatterns/wiki/Strategy-Design-Pattern#usecase-representation)
    * [`Code`](https://github.com/devrath/glowing-designpatterns/wiki/Strategy-Design-Pattern#code)


### **`UseCase Representation`** 
![ImageStorage](https://github.com/devrath/glowing-designpatterns/blob/main/images/strategyDesignDemo1.png)

### **`Code`**
```kotlin
// <--------------> Compression Algorithm and Implementation <--------------->
interface ICompresser {
    fun compress(fileLocation:String)
}

class JpegCompressor : ICompresser {
    override fun compress(fileLocation: String) {
        println("JPEG Compression Logic is applied for file at location: $fileLocation")
    }
}

class PngCompressor : ICompresser {
    override fun compress(fileLocation: String) {
        println("PNG Compression Logic is applied for file at location: $fileLocation")
    }
}
// <--------------> Compression Algorithm and Implementation <--------------->

// <--------------> Filter Algorithm and Implementation <-------------------->
interface IFilter {
    fun apply(fileLocation:String)
}

class RetroFilter : IFilter {
    override fun apply(fileLocation: String) {
        println("Retro Filter Logic is applied for file at location: $fileLocation")
    }
}

class BlackAndWhiteFilter : IFilter {
    override fun apply(fileLocation: String) {
        println("B&W Filter Logic is applied for file at location: $fileLocation")
    }
}
// <--------------> Filter Algorithm and Implementation <-------------------->

/**
 * <----------------> STRATEGY:-> Apply a filter and compress the image <---->
 */
class ImageHandlingStrategy(
    private val fileLocation : String,
    private val imgCompressor : ICompresser,
    private val imgFilter : IFilter
) {

    fun storeImage(){
        // Compress the image
        imgCompressor.compress(fileLocation)
        // Apply filter for the image
        imgFilter.apply(fileLocation)
    }

}
// <----------------> STRATEGY:-> Apply a filter and compress the image <---->

// <----------------> Initiation Logic of Algorithm  <----------------------->
fun main(args: Array<String>) {

    val demo = ImageHandlingStrategy(
        fileLocation = "c/pics/fileName.webp",
        imgCompressor = PngCompressor(),
        imgFilter = RetroFilter()
    )

    demo.storeImage()
}
// <----------------> Initiation Logic of Algorithm  <----------------------->
```