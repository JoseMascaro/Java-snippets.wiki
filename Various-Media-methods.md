```java
//animation
ImageView fooImageView = findViewById(R.id.someId);
//opacity. alpha(0f) represents no opacity. Other methods(translateX, translateY...)
fooImageView.animate().alpha(1f).setDuration(timeInMiliseconds);
//if you want the image to move
footImageView.animate().translationXBy(1000f).setDuration(timeInMiliseconds);
//if you want to rotate it
footImageView.animate().rotation(180f).setDuration(timeInMiliseconds);
//if you want to scale it
footImageView.animate().scaleX(0.5f).scaleY(0.5f).setDuration(timeInMiliseconds);

// Media player
MediaPlayer fooPlayer = MediaPlayer.create(context, R.raw.someAudio)
fooPlayer.start()

```