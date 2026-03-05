# The S3 Quarantine Warden 

## Project Overview
**The S3 Quarantine Warden** is an automated, serverless incident response solution built on AWS. It protects cloud storage environments by automatically detecting and isolating suspicious files the moment they are uploaded to a landing zone. 

This project demonstrates proficiency in **AWS Lambda**, **Event-Driven Architecture**, **IAM Least Privilege**, and **Automated Mitigation** strategies—essential skills for modern SOC and Cloud Security roles.


## Technical Stack
* **Cloud Provider:** AWS (Amazon Web Services)
* **Storage:** Amazon S3 (Landing Zone & Quarantine Jail buckets)
* **Compute:** AWS Lambda (Python 3.12 / Boto3)
* **Permissions:** AWS IAM (Custom roles with AmazonS3FullAccess)
* **Logging:** Amazon CloudWatch

## How It Works
1.  **Ingestion:** A file is uploaded to the `upload-landing-zone-2026` bucket.
2.  **Trigger:** An S3 Event Notification triggers the **S3-Malware-Warden** Lambda function.
3.  **Inspection:** The Python script parses the file name for malicious indicators (e.g., "virus" or "malware").
4.  **Response:** * **Clean Files:** The file is logged as "Safe" and remains in place.
    * **Malicious Files:** The Warden automatically copies the file to the `quarantine-jail-2026` bucket with a `quarantined-` prefix and deletes the original to eliminate the threat.

---

## Technical Walkthrough

### 1. Architectural Setup
The environment consists of two distinct S3 buckets: a landing zone for incoming data and a secured "jail" for isolation.
<img width="1366" height="553" alt="Project_The_S3_Quarantine_Warde_1" src="https://github.com/user-attachments/assets/2e0232f7-9385-44d9-be62-8adaf0343b48" />


### 2. The Warden's Logic (Python/Boto3)
The core automation logic utilizes the AWS SDK for Python (Boto3) to handle real-time object manipulation and decision-making.
<img width="1366" height="768" alt="Project_The_S3_Quarantine_Warde_5" src="https://github.com/user-attachments/assets/e6713f07-1b63-4eda-86c0-43f1d3afd6c4" />


### 3. Proof of Work: CloudWatch Logs
These logs demonstrate the Warden successfully distinguishing between a safe file (`my_resume.pdf`) and a detected threat (`total_virus_malware.txt`), executing the move in milliseconds.
<img width="1366" height="679" alt="Project_The_S3_Quarantine_Warde_10" src="https://github.com/user-attachments/assets/12b00f10-45cb-4562-840b-1c1c20c17409" />


### 4. Successful Mitigation
The final state of the quarantine bucket showing the isolated and renamed malicious object, successfully removed from the production landing zone.
<img width="1366" height="583" alt="Project_The_S3_Quarantine_Warde_9" src="https://github.com/user-attachments/assets/1d1bce81-439f-40da-a24a-563d8a53eabb" />


---

## Key Security Principles Applied
* **Automation in Incident Response:** Reduced Mean Time to Respond (MTTR) by eliminating manual intervention for known threat patterns.
* **Attack Surface Reduction:** Ensuring that suspicious files never persist in a production-accessible landing zone.
* **IAM Security:** Configuring specific service roles to allow the Lambda function to act as a security controller.

## Deployment Guide
1. Create a landing bucket and a quarantine bucket.
2. Deploy the Lambda function with the provided `lambda_function.py`.
3. Attach the `AmazonS3FullAccess` policy to the Lambda execution role.
4. Add an S3 "All object create events" trigger to the Lambda function.
