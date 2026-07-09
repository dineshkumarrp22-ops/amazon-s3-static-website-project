# AWS S3 Static Website Hosting & EC2 Apache Deployment

Deploy a responsive static website using **Amazon S3 Static Website Hosting** and host the same website on an **Amazon EC2 instance** using the **Apache HTTP Web Server**. This project demonstrates how to configure public access, upload website files, enable static website hosting, and deploy the same website on an EC2 instance using Linux commands.

---

## 📖 Project Overview

This project demonstrates two methods of hosting a static website on AWS:

- **Method 1:** Host the website using **Amazon S3 Static Website Hosting**.
- **Method 2:** Deploy the same website on an **Amazon EC2 instance** using the Apache HTTP Server.

The project covers S3 bucket creation, public access configuration, bucket policy, website hosting, EC2 setup, Apache installation, downloading website files using `wget`, and serving the website through Apache.

---

## 🚀 Architecture

```text
                 Website Files
                       │
                       ▼
              Amazon S3 Bucket
         (Static Website Hosting)
                       │
          Public Website Endpoint
                       │
         ┌─────────────┴─────────────┐
         │                           │
         ▼                           ▼
  S3 Website Endpoint          Amazon EC2
                               (Apache HTTP Server)
                                       │
                                       ▼
                              /var/www/html
                                       │
                                       ▼
                             Website via EC2 Public IP
```

---

# 🛠 AWS Services Used

- Amazon S3
- Amazon EC2
- IAM
- Apache HTTP Server (httpd)
- Linux (Amazon Linux)

---

# 💻 Technologies Used

- HTML5
- CSS3
- JavaScript
- Linux
- Apache HTTP Server

---

# 📂 Project Structure

```text
aws-s3-static-website-ec2-deployment/
│
├── README.md
│
├── screenshots/
│   ├── 01-s3-bucket-created.png
│   ├── 02-s3-bucket-policy-configured.png
│   ├── 03-s3-website-files-uploaded.png
│   ├── 04-s3-static-website-hosted.png
│   ├── 05-s3-website-live.png
│   ├── 06-ec2-download-website-using-wget.png
│   └── 07-ec2-apache-website-live.png
│
└── website-files/
```

---

# ⚙️ Prerequisites

- AWS Account
- Amazon Linux EC2 Instance
- SSH or EC2 Instance Connect
- Basic Linux Knowledge

---

# 🚀 Deployment Steps

## Step 1: Create an Amazon S3 Bucket

- Open AWS Console
- Navigate to Amazon S3
- Click **Create Bucket**
- Enter a unique bucket name
- Select AWS Region
- Disable **Block Public Access**
- Create the bucket

---

## Step 2: Upload Website Files

Upload the following files:

```
index.html
timer.html
templatemo-621-luminary-style.css
templatemo-621-luminary-script.js
images/
```

---

## Step 3: Configure Bucket Policy

Go to

```
S3 Bucket
→ Permissions
→ Bucket Policy
```

Paste the following policy.

```json
{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Sid":"Statement1",
      "Effect":"Allow",
      "Principal":"*",
      "Action":"s3:GetObject",
      "Resource":"arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

Replace

```
YOUR-BUCKET-NAME
```

with your bucket name.

---

## Step 4: Enable Static Website Hosting

Navigate to

```
Bucket
→ Properties
→ Static Website Hosting
```

Enable

```
Static Website Hosting
```

Specify

```
Index Document

index.html
```

Save the configuration.

---

## Step 5: Access the Website

Open the generated Website Endpoint.

Example

```
http://bucket-name.s3-website-region.amazonaws.com
```

The website should load successfully.

---

# 🌐 Deploy Website on Amazon EC2

---

## Step 6: Launch EC2 Instance

Launch an Amazon Linux EC2 instance.

Allow inbound rules

- SSH (22)
- HTTP (80)

---

## Step 7: Install Apache

```bash
sudo yum update -y
sudo yum install httpd -y

sudo systemctl start httpd
sudo systemctl enable httpd
```

---

## Step 8: Navigate to Web Directory

```bash
cd /var/www/html
```

---

## Step 9: Download Website Files from S3

Example

```bash
wget https://YOUR-BUCKET.s3.REGION.amazonaws.com/templatemo_621_luminary.zip
```

---

## Step 10: Extract Files

```bash
unzip templatemo_621_luminary.zip
```

---

## Step 11: Copy Website Files

```bash
cp -r templatemo_621_luminary/* /var/www/html/
```

---

## Step 12: Restart Apache

```bash
sudo systemctl restart httpd
```

---

## Step 13: Access Website

Open

```
http://EC2-Public-IP
```

The website should load successfully.

---

# 📸 Project Screenshots

## 1. Amazon S3 Bucket Created

![S3 Bucket](screenshots/01-s3-bucket-created.png)

---

## 2. Bucket Policy Configured

![Bucket Policy](screenshots/02-s3-bucket-policy-configured.png)

---

## 3. Website Files Uploaded

![Website Files](screenshots/03-s3-website-files-uploaded.png)

---

## 4. Static Website Hosting Enabled

![Static Website](screenshots/04-s3-static-website-hosted.png)

---

## 5. Website Running from Amazon S3

![Website Live](screenshots/05-s3-website-live.png)

---

## 6. Download Website on EC2 using wget

![EC2 Download](screenshots/06-ec2-download-website-using-wget.png)

---

## 7. Website Running on EC2 Apache Server

![Apache Website](screenshots/07-ec2-apache-website-live.png)

---

# 📌 Linux Commands Used

```bash
sudo yum update -y

sudo yum install httpd -y

sudo systemctl start httpd

sudo systemctl enable httpd

cd /var/www/html

wget https://YOUR-BUCKET.s3.REGION.amazonaws.com/templatemo_621_luminary.zip

unzip templatemo_621_luminary.zip

cp -r templatemo_621_luminary/* /var/www/html/

sudo systemctl restart httpd

ls
```

---

# 📈 Project Outcome

✅ Created an Amazon S3 Bucket.

✅ Uploaded website files.

✅ Configured Bucket Policy.

✅ Enabled Static Website Hosting.

✅ Hosted a static website using Amazon S3.

✅ Launched an Amazon EC2 Instance.

✅ Installed Apache HTTP Server.

✅ Downloaded website files using wget.

✅ Extracted and deployed website files.

✅ Hosted the same website on EC2 using Apache.

✅ Successfully accessed the website using both:

- Amazon S3 Website Endpoint
- EC2 Public IP Address

---

# 🎯 Learning Outcomes

- Amazon S3 Bucket
- Static Website Hosting
- Bucket Policy
- Public Access Configuration
- EC2 Instance Deployment
- Apache HTTP Server
- Linux Commands
- wget
- unzip
- HTML/CSS/JavaScript Deployment
- AWS Cloud Fundamentals

---

# 📌 Future Enhancements

- Deploy using AWS CloudFront
- Enable HTTPS with ACM
- Configure Route 53 Custom Domain
- Automate Deployment using CodePipeline
- Deploy with CI/CD using GitHub Actions

---

# 👨‍💻 Author

**Dineshkumar R**

**GitHub: https://github.com/dineshkumarrp22-ops**

**LinkedIn: www.linkedin.com/in/dinesh-kumar-engr** 
---

## ⭐ If you found this project helpful, please consider giving it a Star!
