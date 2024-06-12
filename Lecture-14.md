## Androwarn

Androwarn is a tool designed to help in the analysis of Android applications by generating analysis reports. It detects potential security issues and vulnerabilities in Android APK files. Here are the steps to use Androwarn for Android malware analysis:

Step 1: Install Dependencies Androwarn requires certain dependencies to be installed. Ensure you have Python installed, and then install the necessary Python packages.

Install Python version 3.7.1

Activate Python Virtual Environemnt

`. ./venv/bin/activate`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/3f9bd202-12db-414d-a5c8-76c430a19144)

Step 2: Download Androwarn Download the Androwarn tool from its official GitHub repository.

` git clone https://github.com/maaaaz/androwarn.git`

`cd androwarn`

Install all required packages from requirement.txt

`pip install requirement.txt`

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/c7b7fa95-021c-46d3-9baf-a983f9929ca9)

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/4ec94aea-4ea3-44f8-9d0f-15a000527002)

Step 3: Manually Install Androguard


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/189e216f-7995-491a-8e62-c415492be732)

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/adbe6bae-42b9-4a0c-be9e-c6835938c826)

Step 4: Run Androwarn


` python androwarn.py -i diva-beta.apk -r html -v 3`

Execute Androwarn to analyze the APK file. diva-beta.apk with the path to your APK file.


![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/7e219485-a487-4bff-9bb1-23f543085cf3)

Step 5: Review the Output

Androwarn will generate a detailed report based on the analysis of the APK file. This report will highlight various aspects such as potential security issues, suspicious behaviors, and other vulnerabilities.

![image](https://github.com/RagulKrishnan21/Android-Security/assets/140303514/257d27ac-f40f-4edc-988e-0a9226f198d6)

Step 6: Interpret the Results

Examine the report to understand the potential threats and vulnerabilities present in the APK file. The report will categorize findings and provide insights into what the APK might be doing.
