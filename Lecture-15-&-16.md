## CRYLOGGER

CRYLOGGER is a tool that checks Android apps for mistakes in how they use cryptography, which is a way to secure data. These mistakes, called crypto misuses, happen when the encryption methods aren't used correctly according to security guidelin

## Here's how CRYLOGGER works:

* **Automatic Detection:** CRYLOGGER finds crypto misuses in your Android app automatically.
* **No Code Analysis Needed:** No need for manual code analysis, CRYLOGGER does it for you.
* **How it Works:** It runs your Android app on the official Android Emulator.
* **Testing Methods:** It tests your app either by randomly interacting with it (like a Monkey) or by using the actions you perform on the emulator's interface.

So, it's like having a tool that watches your app running on a virtual Android device and checks if it's using encryption properly without you having to dive into the code yourself.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/729c0f6b-be2f-43b7-804e-f5c4bfb5eb5c)

CRYLOGGER runs your app by using Monkey or the user-interface events you send to the emulator.

`adb shell monkey -p your.package.name -v 500`

For ex, as shown above frameworks and libcore can be changed accordingly to create a new android distribution and to have our emulator a different logging functionality.Likewise many changing logging functionality of the open source android OS and making it their own Android distributions.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/d2ff0ccb-90c5-4ebf-91d3-ea6d193abff9)

It will make logs and specifies the analysis made upon cryptographic functionalities of the application.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/85f657af-8c76-415f-9482-93475f8acf3a)

Above is the repositories that contains source codes of the released android versions and by changing the logging functionality of the desired version of android, new distribution is created on our own.

