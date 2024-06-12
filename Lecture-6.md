### Install DIVA(Damn Insecure and Vulnerable APP) by using the following adb command.

` abd install diva-beta.apk`

## 1. Insecure Logging

Insecure logging occurs when developers intentionally or unintentionally log sensitive information such as credentials, session IDs, financial details etc...

To get the logcat information type in `adb logcat | grep-i "credit card"` for Linux or `adb logcat | Select-String "credit card"` for Windows.

In the app type in some number in the EditText field and click `check out` button. A toast message saying an error occured is shown and this error has been logged in logcat along with the input entered.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/3e9d0ab2-7d01-4a26-8147-7e24a86046c1)

The Decompiled source code can be viewed using JADX to see the LogActivity class where the vulnerability occurs.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/ceb394aa-0691-43f6-bdec-642bce3f1d90)

## 2. Hardcoding Issues- Part 1

Developers sometimes will hardcode sensitive information for ease.

If we observe HardcodeActivity in the decompiled source code, the vendor key has been hardcoded in to the source code. This can be used to gain unauthorised access.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/58bf358b-05df-4595-ae83-33e17a9c5146)

Enter the above vendor key in the app and toast message will apppear saying Access Granted.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/84050ab3-ee94-4188-ae3b-81fe6f2188c7)

## 3. Insecure Data Storage- Part 1

Insecure data storage is the result of storing confidential information insecurely on the system i.e. poor encryption , plain text, access control isseus etc...

Enter a username and password in the given EditText fields and click on `SAVE `button.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/f52609e5-5fbc-4e41-be98-c81643ea7ab0)

Use the adb shell to explore the file sytem used by the application.

Inside the /data/data/jakhar.aseem.diva directory, notice that there are databases and shared_prefs directory.

Viewing the `.xml `reveals the username and passsword we used earlier to login to the application.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/0859af3f-6d03-4746-8763-dc73a33f5013)

The piece of code that cause this vulnerability can be seen by decompiling the app using JADX.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/8c161078-3a3e-41be-874e-2572f296a500)


## 4. Insecure Data Storage- Part 2

Enter a username and password in the EditText section.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/6eb46943-3cb0-4cb1-b266-7368d355b5d1)

Use adb shell to explore the file system used by the application.

The application data aswell as it's database and shared_prefs is stored in the location` /data/data/jakhar.aseem.diva directory .`

There is a new file in the database folder.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/bff273cf-e501-4654-9153-2aba680bda39)

Use sqlite3 to interact with the database file tp reveal all the tables present and list the username and password. Open the ids2 database and enter select * from myuser; to view the saved username and password

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/d4d53d86-e61a-46f0-98c4-3bc3bb7e2dc7)

The piece of code that cause this vulnerability can be seen by decompiling the app using JADX.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/8e09250f-40fb-4ddb-adcd-8e71e40213cb)

## 5. Insecure Data Storage- Part 3

Enter a username and password in the EditText field

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/f5e9df3a-a9c0-4a4b-a869-b6ae23e65f5a)

Use adb shell to explore the file system used by the application.

Inside the /data/data/jakhar.aseem.diva directory, observe that there is a new file with the name` uinfo-1455578291tmp`. Display the contents of the file using the cat `uinfo-1455578291tmp`  command to reveal the username and password.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/8fb20bba-3835-4430-b483-4e6c85f4a028)

The piece of code that cause this vulnerability can be seen by decompiling the app using JADX.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/2824412c-bcca-43b3-bf29-41317bfc5237)

## 6. Insecure Data Storage- Part 4

Enter a username and password in the EditText field.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/601c515b-3aa4-4e0e-b438-07c272f946fe)

The piece of code that cause this vulnerability can be seen by decompiling the app using JADX. It shows us the location and name of the file where the username and password is being stored.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/3ea3ab87-da13-4966-8df3-fd51eae046ea)

The location of the file is in sdcard. Since it is hidden use ls -a to view the filename and use cat to view its contents.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/bf4d349b-7dff-44bb-b039-0555faf01402)








