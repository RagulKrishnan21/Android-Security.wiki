### Android Debug Bridge (adb)


It is a versatile command-line tool that lets you communicate with a device.The adb command facilitates a variety of device actions, such as installing and debugging apps. adb provides access to a Unix shell that you can use to run a variety of commands on a device.

1.Client: Sends commands. The client runs on your development machine. You can invoke a client from a command-line terminal by issuing an adb command.

2.Daemon (adbd): Runs commands on a device. The daemon runs as a background process on each device. The daemon on the Android device connects with the server on the host PC over USB or TCP, which connects to the client that is used by the end-user over TCP.

3.Server: Manages communication between the client and the daemon. The server runs as a background process on your development machine. The default port number on which the adb server runs is 5037.

adb is included in the Android SDK Platform Tools package, which is installed at ${ANDROID_HOME}/platform-tools/

After the PATH environment variable is set appropriately, we verify the program execution by typing adb in the terminal

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/d512e325-5432-4207-b97b-ff09d1366a84)

****Android Virtual Device (AVD) is started by typing the following command-****

``emulator -list-avds``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/58a8f2eb-bf40-4c86-bc30-f1f6b2c8e70a)

``emulator -avd Pixel_3a_API_34 -gpu off``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/187181fd-7abf-4b41-8c16-d73de7eb8f41)

****Basic ADB Commands****

``adb devices``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/580b0c75-8ce2-49a7-84dc-b1e9a07b5d53)

`` adb-s emulator-5554 shell``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/06392471-4540-4d4c-8054-d3d01de62c90)

Basic commands-

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/e80e0180-267f-416e-b1fa-fa4c646372b0)

pm (Package Manager) is an utility program for retrieving various kinds of information related to theapplication packages that are currently installed on the device.

``pm list packages``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/5ac6bf50-c8b0-4674-adf3-ff6aab35de45)

``pm list packages | grep youtube``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/163d4a5b-a61f-40d1-be47-de0df5966ff3)

pm list packages has various options to configure the output.-3 option is used to filter and display only show third party packages.-s option is used to filter and display only system packages

``pm list packages -3``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/2fc7bd30-1bbf-48f3-ae8a-43e70c3bfac5)

``ps -A | grep youtube``

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/d22ce95a-021c-4fe9-bd96-28f0bf06f6a2)

pm path is used to get the path of the installed APK file.

`pm  path com.google.android.youtube`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/a9e1a2cc-2dcd-4a14-b8e3-1693f19ae46a)

then Exit

`adb pull /product/app/YouTube/YouTube.apk`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/956782e4-7039-47ae-a9dd-e3d868882db9)

`dir`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/888658cc-c235-427b-990c-8165d4075672)

`echo "This is some file" > somefile.txt`

`adb push somefile.txt /sdcard/`








