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

//VideoView
VideoView videoView = (VideoView) findViewById(R.id.someVideo);
videoView.setVideoPath("android.resource://" + getPackageName() + "/" + R.raw.someVideo)
//Media controller for the videoView
MediaController mediaController = new MediaController(this);
mediaController.setAnchorView(videoView);
videoView.setMediaController(mediaController);
videoView.start();

//get the view id
int id = view.getId();
String ourId = "";
ourId = view.getResources().getResourcesEntryName(id);

int resourceId = getResources().getIdentifier(ourId,"raw","com.example.josemascaro.basicphrases");
MediaPlayer mplayer = new MediaPlayer(this,resourceId);
mplayer.start();

Log.i("Id","ourId");
```