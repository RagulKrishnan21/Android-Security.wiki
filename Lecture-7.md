## 7. Input Validation Issues- Part 1

Enter some values in the EditText field.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/9700d92c-8276-47bf-86b9-45852a861ebb)

By observing the `MainActivity`, it can be see that the particular functinality uses `SQLInjectionActivity.class`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/4d6be305-6f07-4aaa-a093-5ab4dd7f21a4)

The following piece of codde shows that the fuctionality has a SQL injectino vulnerbaility.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/14235596-6066-4d14-9ce6-602efc8d86dc)

Enter 1' OR 1=1-- so that the above SQL query becomes :


`SELECT * FROM sqliuser WHERE user ='1' OR 1=1--' `

The WHERE clause condition gets evaluated to FALSE or TRUE which is equivalent to TRUE, hence all the records in the database are displayed in the Toast message.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/748558a4-1c0b-48a5-8a28-de45c28d432d)

## 8. Input Validation Issues- Part 2

Enter some values in the EditText field.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/8aae45bd-bf39-4ec2-bc17-8994bb540589)

Enter a sensitive path like `file:///data/data/jakhar.aseem.diva/shared_prefs/jakhar.aseem.diva_preferences.xml`

Which only the application has access to and normal user of the device does not have access to. We can observe that the file contents are displayed in the WebView.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/7151df16-48f8-4058-9bd1-4d767959ab01)

We observe the decompiled source code and open the InputValidation2URISchemeActivity in the JADX.

We observe that the user input value in the EditText field is used directly to load in the WebView without any sanitization or validation.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/fe225e7b-15ed-45d4-9e1b-ff4915edbbda)





