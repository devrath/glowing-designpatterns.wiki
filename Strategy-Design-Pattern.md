![95223942-77cc-4afc-9451-698a2b5e1f79-jumbo21x9_militarystrategyjpeg](https://github.com/devrath/glowing-designpatterns/assets/1456191/fcc1b58b-9545-4770-a20d-12a28c1e6f3a)




# Why we use this pattern
- This design pattern is similar to the `state design pattern` but they are not exactly the same.
- We use the `Strategy` design pattern to have a feature implementation applied to a module, tomorrow we can change the feature for that module by adding a different mechanism to the module without modifying the module itself.
- Clients can choose the type of features applied to the module based on their wish.
- This is different from the `state design pattern` in a way because they're all the implementations have the same states but a different way of using the states, but in the `strategy design pattern` entire feature is different. 


***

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