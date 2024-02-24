![Composition (1)](https://github.com/devrath/glowing-designpatterns/assets/1456191/8d89bc17-efbd-47fb-aec7-775d78a59fa3)

## `Definition`
When an object contains references to another object, It is called a composition

## `Example`
_**In the code below, When we create an object of a student, this object contains references to other objects.**_
```java
class Student {

  private Places places;
  private Address address;

  Student(Places places, Address address){
     this.places = places;
     this.address = address;
  }

  public void performStudy(){
     // Performing studies
  }

}
```