![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/2e74bb79-381e-4de1-bb8f-7ced135d1047)

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/019073db-292b-403c-9c2b-9d154f2df7d8)

## java code

```
// java/com/example/yourproject/MainActivity.java
package com.example.yourproject;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private EditText numberInput;
    private TextView resultText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        numberInput = findViewById(R.id.numberInput);
        resultText = findViewById(R.id.resultText);
        Button checkButton = findViewById(R.id.checkButton);

        checkButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                checkArmstrongNumber();
            }
        });
    }

    private void checkArmstrongNumber() {
        String input = numberInput.getText().toString();
        if (input.isEmpty()) {
            resultText.setText("Please enter a number.");
            return;
        }

        int number = Integer.parseInt(input);
        if (isArmstrong(number)) {
            resultText.setText(number + " is an Armstrong number.");
        } else {
            resultText.setText(number + " is not an Armstrong number.");
        }
    }

    private boolean isArmstrong(int number) {
        int originalNumber = number;
        int result = 0;
        int n = String.valueOf(number).length();

        while (number != 0) {
            int digit = number % 10;
            result += Math.pow(digit, n);
            number /= 10;
        }

        return result == originalNumber;
    }
}


```


## XML code

```
<!-- res/layout/activity_main.xml -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    tools:context=".MainActivity">

    <EditText
        android:id="@+id/numberInput"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter a number"
        android:inputType="number" />

    <Button
        android:id="@+id/checkButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Check Armstrong Number" />

    <TextView
        android:id="@+id/resultText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text=""
        android:textSize="18sp"
        android:paddingTop="16dp" />
</LinearLayout>


```

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/9b2de5b6-ecfd-4e73-a8ba-b97ae5dcfe80)

