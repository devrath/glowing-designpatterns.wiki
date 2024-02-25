![test](https://github.com/devrath/glowing-designpatterns/assets/1456191/8145e1ce-4f52-4b21-98b0-3d58df4eccfa)

## `About Inheritance to watch out for`
* Inheritance is a powerful tool for code reuse but if used inappropriately, It could lead to building fragile software.
* So inheritance is not bad in general.
* Hey but say the hierarchy is a problem only when the class inheritance 

## `Instead what to do as solution`
* Instead of existing a class, Provide a private field that references the class that we were supposed to inherit.

## `So when to use inheritance anyway`
* It is a good choice to use inheritance when the `new class` ---> `is a` --> `sub-class` of the `parent-class`
* Basically when the new class is a subtype of the parent