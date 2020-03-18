## Create a Handler
```java
final Handler handler = new Handler();
Runnable run = new Runnable(){
  @Override
  public void run(){
    //insert code to run every second
    handler.postDelayed(this, 1000);
    Log.i("Hello","Must have passed 1 second")

  }
};

handler.post(run);
```
[Handler Documentation](https://developer.android.com/reference/android/os/Handler#postDelayed(java.lang.Runnable,%20java.lang.Object,%20long))