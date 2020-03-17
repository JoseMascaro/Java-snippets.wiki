```java
   //animation
   ImageView fooImageView = findViewById(R.id.someId);
   //opacity. alpha(0f) represents no opacity. Other methods(translateX, translateY...)
   fooImageView.animate().alpha(1f).setDuration(timeInMiliseconds)
```