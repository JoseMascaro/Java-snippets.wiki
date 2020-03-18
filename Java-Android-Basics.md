## Basic Imports
```java
import android.support.v7.app.AppCompatActivity
import android.os.Bundle
```

## Basic Main Class
```java
public class MainActivity extends AppCompatActivity {
      System.out.print("Hello World")
    }
```

## Toast
```java
    //How to make a Toast
    Toast.makeText(MainActivity.this,"The message goes here", Toast.LENGHT_SHORT).show();
```

## Views
### Get a View
```java
    //Get a View to get the properties(onClick)
    public void clickFunction(View view){
        EditText myTextField = (EditText)findViewById(R.id.myTextField);
        Log.i("Info",myTextField.getText().toString());
    }
```
### Update a View
```java
    //How to update an image in an ImageView
    ImageView image = (ImageView) findViewById(R.id.catImageView);
    image.setImageResource(R.drawable.cat2); //cat2 is the image that you want to show
```
### Get Numbers from an EditText
```java 
    //Get numbers from an EditText
    EditText dollarAmountEditText = (EditText) findViewById(R.id.dollarAmountEditText);
    Double dollarAmountDouble = Double.parseDouble(dollarAmountEditText.getText().getString());
    Double poundAmount = dollarAmountDouble * 0.75;
    //Show all decimals
    Toast.makeText(MainActivity.this, "$" + poundAmount.toString(), Toast.LENGHT_SHORT).show();
    //If you only want to show two decimals
    Toast.makeText(MainActivity.this, "$" + String.format("%.2f", poundAmount), Toast.LENGHT_SHORT).show();
```
    
    

