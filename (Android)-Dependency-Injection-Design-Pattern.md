## General reference scenario
* Dependency Injection is like moving into a fully furnished apartment, Whatever you need is already there.
* There is no option of waiting for the furniture to arrive or using some complex set of instructions to set the furniture.
* In terms of software in programming, dependency injection involves building the object but during this moment all the required parameters required for building the object are already available.
* The new object that we are preparing does not explicitly need to build the parameters that are used to build the object.
* There are also scenarios in android application development where we use the same objects in multiple places. Say `shared preferences instance`, `retrofit instance` etc.
* Instead of creating multiple objects in the application we can have just one instance and reuse it across the application.
* Android has some dependency injection frameworks like `dagger`, `koin`, `hilt`

### *Lets consider Dagger*

* **Prepare the module defining the objects that we inject**
```kotlin
@Module
class AppModule(private val app: Application) {
  @Provides
  @Singleton
  fun provideApplication(): Application = app

  @Provides
  @Singleton
  fun provideSharedPreferences(app: Application): SharedPreferences {
    return app.getSharedPreferences("prefs", Context.MODE_PRIVATE)
  }
}
```
* **Prepare the component where we define in which places we inject the object**
```kotlin
@Singleton
@Component(modules = [AppModule::class])
interface AppComponent {
  fun inject(activity: MainActivity)
  // ...
}
```
* *The component ties together where the dependencies are coming from, the modules, and where they’re going to, the injection points.*
* Inject the dependencies 
```kotlin
@Inject lateinit var sharedPreferences: SharedPreferences
```
