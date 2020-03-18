A list view is an adapter view that does not know the details, such as type and contents, of the views it contains. Instead list view requests views on demand from a ListAdapter as needed, such as to display new views as the user scrolls up or down.

## Add Items to the ListView

### Get a ListView by Id
```java
ListView myListView = (ListView) findViewById(R.id.idOfTheListView);
```
### Create an ArrayList
```java
ArrayList<String> myFamily = new ArrayList<String>();
myFamily.add("Item1");
myFamily.add("Item2");
```
### Create an ArrayAdapter an assign it
```java
ArrayAdapter<String> arrayAdapter = new ArrayAdapter<String>(this,android.R.layout.simple_list_item_1,myFamily);
myListView.setAdapter(arrayAdapter);
```



