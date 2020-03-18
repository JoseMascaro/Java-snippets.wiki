## Animation

opacity. alpha(0f) represents no opacity.
```java
//animation
ImageView fooImageView = findViewById(R.id.someId);
fooImageView.animate().alpha(1f).setDuration(timeInMiliseconds);
```

### Move Image
```java
ImageView fooImageView = findViewById(R.id.someId);
footImageView.animate().translationXBy(1000f).setDuration(timeInMiliseconds);
```

### Rotate Image
```java
ImageView fooImageView = findViewById(R.id.someId);
footImageView.animate().rotation(180f).setDuration(timeInMiliseconds);
```
### Scale the Image
```java
ImageView fooImageView = findViewById(R.id.someId);
footImageView.animate().scaleX(0.5f).scaleY(0.5f).setDuration(timeInMiliseconds);
```

## Media Player
```java
MediaPlayer fooPlayer = MediaPlayer.create(context, R.raw.someAudio)
fooPlayer.start()
```
## Video View
```java
VideoView videoView = (VideoView) findViewById(R.id.someVideo);
videoView.setVideoPath("android.resource://" + getPackageName() + "/" + R.raw.someVideo)
```
## Media Controller
```java
MediaController mediaController = new MediaController(this);
mediaController.setAnchorView(videoView);
videoView.setMediaController(mediaController);
videoView.start();
```
## View Id

```java
int id = view.getId();
String ourId = "";
ourId = view.getResources().getResourcesEntryName(id);

int resourceId = getResources().getIdentifier(ourId,"raw","com.example.josemascaro.basicphrases");
MediaPlayer mplayer = new MediaPlayer(this,resourceId);
mplayer.start();

Log.i("Id","ourId");
```
