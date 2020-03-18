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

## Create a CountDownTimer
Schedule a countdown until a time in the future, with regular notifications on intervals along the way.

Example of showing a 30 second countdown in a text field:

```java
new CountDownTimer(30000, 1000) {

     public void onTick(long millisUntilFinished) {
         mTextField.setText("seconds remaining: " + millisUntilFinished / 1000);
     }

     public void onFinish() {
         mTextField.setText("done!");
     }
  }.start();
```

[CountDownTimer Documentation](https://developer.android.com/reference/android/os/CountDownTimer)