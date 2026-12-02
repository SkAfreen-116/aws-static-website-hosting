# Static Website Hosting Using AWS S3 and CloudFront

## Project Overview
This project demonstrates how to host a static website using Amazon S3 and Amazon CloudFront. It uses CloudFront Origin Access Control (OAC) to securely access a private S3 bucket.

## AWS Services Used
- Amazon S3 – Stores website files.
- Amazon CloudFront – Distributes website content.
- Origin Access Control (OAC) – Provides secure access between CloudFront and S3.

## Architecture
User → CloudFront → Private Amazon S3 Bucket

## Implementation Steps
1. Created an Amazon S3 bucket.
2. Uploaded HTML, CSS and JavaScript files.
3. Kept S3 Block Public Access enabled.
4. Created a CloudFront distribution.
5. Configured Origin Access Control (OAC).
6. Connected CloudFront to the S3 bucket.
7. Configured the default root object as index.html.
8. Tested website access using the CloudFront URL.

## Live Demo
Add your CloudFront URL here.

## Project Features
- Static website hosting.
- Secure private S3 bucket.
- HTTPS access through CloudFront.
- Content delivery using CloudFront.

## Learning Outcomes
- Understanding Amazon S3.
- Understanding CloudFront distributions.
- Implementing Origin Access Control.
- Learning secure cloud content delivery.

Future Improvements
- Connect a custom domain using Route 53.
- Configure a custom SSL certificate using ACM.
- Explore AWS monitoring and security services.

