# Reverse Engineering of Android App

APK Tool

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/d5c779db-90cc-4f62-8786-30f8b29b1043)

Decomiplation: Trying to reach to Source Code From Executable File. Here .dex means Dalvik Executable Code Format

`apktool d .\app-debug.apk -o test`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/0d89b4cb-56ea-419b-9389-3e2f7b88cb27)

We observe that the testsample directory does not contain the classes.dex and resources.arsc files previously present in the ZIP file. We observe that there is a apktool.yml file created in the directory. We also observe that there is another AndroidManifest.xml in a new directory called original. We also observe that there is a new directory called smali which was decompiled from the classes.dex file present in the original APK ZIP archive.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/d5a338d6-f468-413a-897d-7ccbabf1b857)

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/3907a072-2ef2-43e1-a95a-3e21783125ed)

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/40d3beaf-db5c-425b-a660-acb918206915)

## Now Jadx Tool

jadx is a Dex to Java decompiler. It is a command line and GUI tools for producing Java source code from Android Dex and Apk files

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/c80ddcfb-cf14-4575-863a-0adb71eae325)

The decompiled JAVA source code is seen in the JADX window.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/c2deec53-a89c-4b9a-a713-21e43c80fdb1)

We can save the decompiled JAVA source code as a Gradle project.




