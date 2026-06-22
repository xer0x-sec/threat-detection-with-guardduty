# Threat Detection with GuardDuty

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-guardduty)

**Author:** xerox.freak@outlook.com  
**Email:** xerox.freak@outlook.com

---

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_v1w2x3y4)

---

## Introducing Today's Project!

### Tools and concepts

The services I used were, CloudFormation, GuardDuty, S3 bucket, EC2 instance, and IAM. The key concepts I learnt include were SQL injection, command injection, CloudShell operations for objects creation/deletion, and lastly Malware Protection for S3.

### Project reflection

This project took me approximately 4 hours including the demos, documentations and Lifecycle management. The most challenging part was infiltrating with stolen credentials over the AWS environment. It was most rewarding to get a hold of the secret stored in S3 bucket. being protected in state.

I did this project to learn about threat detection and protection with GuardDuty, got to learn more about injection techniques in practical attempts such as SQL injection and Command injection. This project did met expectation set and was challenging enough to prevail.

---

## Project Setup

To set up this project, I deployed CloudFormation template that launches an insecure web app (OWASP Juice Shop). The three main components are the web app infrastructure, an S3 bucket and GuardDuty for detection and analysis of my environment.

The web app deployed is called OWASP Juice Shop, which is a test app built with many security flaws for learning. To practice my GuardDuty skills, I will be deploying a replica with the CloudFormation template defined in a YAML file. And, further attempt to break in the Juice Shop for seeking the results of the GuradDuty detection and analyze the findings.

AWS GuardDuty is an AI-powered threat detection service, which states that it is crafted to trace any potential security risks or attacks within the apps and AWS resources/environment. It is ML built thereby is tracks the unusual activity it presents with alerts for us to investigate further.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_n1o2p3q4)

---

## SQL Injection

The first attack I performed on the web app is SQL injection, which means inserting the malicious SQL code into an application's database queries. SQL injection is a security risk because attackers can bypass the login/ authentication, steal valuable data or even change the database structure. SQL injection is most common vulnerability attackers exploit over web apps.

My SQL injection attack involved parsing a key string into the username section as ' or 1=1;--. This is not a random string, it comprises of several parts knit together for bypassing the SQL queries set in place for the Authentication page. 

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_h1i2j3k4)

---

## Command Injection

The next, I used command injection, which is another serious security vulnerability to insertion techniques. In this, the web server mistakenly executes the commands which were meant to be stored only. The Juice Shop web app is vulnerable to this because it expected a username as straightforward but will be receiving a command instead, which in turn will be executed while processing other than just storing as record.

To tun the command injection, I added a command in the username field of the authenticated Admin account over the Juice Shop Web app. The script comprises of several parts which work for stealing AWS credentials stored over the EC2 instance where the Web App is hosted.


![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_t3u4v5w6)

---

## Attack Verification

To verify the attack's success, I checked with the 'JuiceShopURLcloudfront.net/assets/public/credentials.json' which was the path assigned in the script command for storing the credentials. The credentials page showed me that the 'AccessKeys' are exposed that are associated with the IAM user account for accessing AWS services, which posses a serious risk, if a hacker is able to get this information.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_x7y8z9a0)

---

## Using CloudShell for Advanced Attacks

The attack continues in CloudShell, because the CloudShell temporarily creates a different ID for tasks delegated, though uses the same set of permissions as per the Login user account. Moreover, the CloudShell commands will make the AWS GuardDuty alarmed because we will be using the stolen Access Keys and use the same for purposes that should not be the idealistic deed.

In CloudShell, I used the wget command to fetch information or file from the internet, here, specifically obtaining file- 'credentials.json'. Next, I ran a command to view the contents of the file using the cat and jq which interprets as- 'cat' short of 'concatenate' (also used to view content) and 'jq' is a processor for JavaScript Object Notation(JSON) files.
The command executed in the CloudShell was: "cat file_name.json | jq"

I then set up a profile, called stolen, to store and save all the credentials retrieved earlier, such as Access Key ID, Secret Key and Token (session). I had to create a new profile because the stolen credentials will let an attacker navigate across the AWS environment. Apparently. the attacker wouldn't have access automatically.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_j9k0l1m2)

---

## GuardDuty's Findings

After performing the attack, GuardDuty reported a finding within 5 minutes, for the unauthorized access of the S3 bucket. Findings are alarms or notifications from GuardDuty for the suspicious activity also inclusive of the what/when/where/who of the attack.

GuardDuty finding was called "Credentials for the EC2 instance role Project_Role were used from a remote AWS account" which means, unprecedented access have been made for the Access Keys setup. Anomaly detection was used because the behavior was out of ordinary and unexpected.

GuardDuty's detailed finding reported that the Credentials created exclusively for an EC2 instance using instance role 'x' have been used by a remote account in AWS only. This signifies the propagation of attack i.e. the origin, resource impacted, destination, method applied, action, actor, location and time as well. 

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_v1w2x3y4)

---

## Extra: Malware Protection

For my project extension, I enabled Malware protection for S3. Malware is derived from the terms Malicious Software, which means a program written for ill-intents such as stealing data/credentials, obstructing tasks or other processes, memory hogging, etc.

To test Malware Protection, I uploaded and EICAR file to the S3 bucket setup with Malware Protection enabled. The uploaded file won't actually cause damage because, it was written in a way so the Antivirus on a system can detect the file.

Once I uploaded a EICAR file, GuardDuty instantly triggered a detection and flagged the file as potentially malicious. This verified that the GuardDuty is now active with S3 bucket for Malware protection. Additionally, the file was marked as 'EICAR-Test-File (not a virus)'.

![Image](http://learn.nextwork.org/grateful_beige_loyal_rhinoceros/uploads/aws-security-guardduty_sm42x3y4)

---
