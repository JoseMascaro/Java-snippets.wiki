A list view is an adapter view that does not know the details, such as type and contents, of the views it contains. Instead list view requests views on demand from a ListAdapter as needed, such as to display new views as the user scrolls up or down.

[ListView Documentation]{https://developer.android.com/reference/android/widget/ListView}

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

## Set ListView onClickListener 
```java
myListView.setOnItemClickListener(new AdapterView.OnItemClickListener(){
   @Override
   public void onItemClick(AdapterView<?> parent, View view, int position, long id){
     Log.i("Person tapped: ", myFamily.get(position));
   }
});
```





