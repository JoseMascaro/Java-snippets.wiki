[Documentation](https://www.w3schools.com/java/default.asp)

## Java Basic Imports
```java
    import java.util.*;
```
## Default main class
```java
    public class MyClass {
      public static void main(String args[]) {
        int x=10;
        int y=25;
        int z=x+y;

        System.out.println("Sum of x+y = " + z);
      }
    }
```
## Variables
Variables are containers for storing data values.
```java
      byte myByte;
      short myShort;
      char myChar;
      int myInt;
      long myLong;
      float myFloat;
      double myDouble;
```
[Variables](https://www.w3schools.com/java/java_variables.asp)

## List
The ArrayList class is a resizable array, which can be found in the java.util package.

The difference between a built-in array and an ArrayList in Java, is that the size of an array cannot be modified (if you want to add or remove elements to/from an array, you have to create a new one). While elements can be added and removed from an ArrayList whenever you want.
```java
      List list = new ArrayList();
      list.add(popup);
      list.remove(index);
      list.get(index)
      list.lenght;
      //To print all the list we use
      System.out.println(list.toString());
```
[List](https://www.w3schools.com/java/java_arraylist.asp)

## Map
A HashMap however, store items in "key/value" pairs, and you can access them by an index of another type (e.g. a String).

One object is used as a key (index) to another object (value). It can store different types: String keys and Integer values, or the same type, like: String keys and String values.

```java
       Map map = new HashMap();
       map.put("father", "rob");
       map.remove("father");
       map.get(key);
       map.size();
       //To print all the map we use
       System.out.println(map.toString());
``` 
[Map](https://www.w3schools.com/java/java_hashmap.asp)

       

