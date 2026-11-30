# Day 39: Hosting a Static Website on Amazon S3

## Overview

For Day 39 of the KodeKloud 100 Days of AWS challenge, I worked on hosting a static website using Amazon Simple Storage Service (Amazon S3).

The objective was to deploy a publicly accessible static website by creating an S3 bucket, enabling static website hosting, configuring public access permissions, and uploading an HTML file.

I completed the task using the AWS Management Console and the AWS client host.

## Objectives

- Create an S3 bucket named `nautilus-web-736088590`.
- Enable static website hosting.
- Configure `index.html` as the index document.
- Allow public access to the website.
- Upload the provided `index.html` file from the AWS client host.
- Verify that the website is accessible through its S3 website endpoint.

## Architecture and Implementation

### 1. Creating the S3 Bucket

I navigated to Amazon S3 in the AWS Management Console and created a bucket with the following configuration:

| Configuration | Value |
|---|---|
| Bucket name | `nautilus-web-736088590` |
| Storage service | Amazon S3 |
| Region | AWS lab region |
| Object ownership | Default setting |

The S3 bucket serves as the storage location for the website's static assets, including HTML, CSS, JavaScript and images.

### 2. Configuring Public Access

By default, Amazon S3 applies security controls that prevent unintended public access to buckets.

Since the task required the website to be accessible to external users, I disabled the bucket-level Block Public Access settings.

I acknowledged the associated security warning before saving the configuration.

**Why this was necessary:**

Disabling Block Public Access allows the bucket to accept public access permissions, subject to other applicable AWS security controls. It does not automatically make the bucket publicly accessible.

### 3. Enabling Static Website Hosting

Under the bucket's Properties tab, I enabled Static Website Hosting and selected the option to host a static website.

I configured the following:

| Setting | Configuration |
|---|---|
| Static website hosting | Enabled |
| Hosting type | Host a static website |
| Index document | `index.html` |

The index document specifies the default page Amazon S3 serves when visitors access the root of the website.

### 4. Configuring the Bucket Policy

To grant external users permission to retrieve website files, I added the following bucket policy under the Permissions tab:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::nautilus-web-736088590/*"
    }
  ]
}
```

**Policy breakdown:**

- `Effect: Allow` – Grants the specified permission.
- `Principal: *` – Applies to everyone, including anonymous internet users.
- `Action: s3:GetObject` – Allows users to retrieve objects from the bucket.
- `Resource` – Specifies all objects inside the S3 bucket.

This policy provides public read access without granting visitors permission to upload, modify or delete objects.

### 5. Uploading the Website File

The provided `index.html` file was located in the `/root/` directory of the AWS client host.

I used the AWS client environment to upload the file into the S3 bucket.

After the upload, I verified that `index.html` appeared in the bucket's Objects tab.

The HTML file contains the actual webpage content that Amazon S3 serves to visitors.

### 6. Verifying Website Accessibility

After completing the configurations, I returned to the bucket's Properties tab and located the Bucket Website Endpoint under Static Website Hosting.

I opened the endpoint in a browser to verify that the website was accessible.

The website was successfully hosted and accessible through its S3 static website endpoint.

## How the Solution Works

The request flow is as follows:

1. A user enters the S3 website endpoint in a browser.
2. Amazon S3 receives the HTTP request.
3. Static website hosting identifies `index.html` as the default document.
4. S3 evaluates the applicable access permissions.
5. The bucket policy allows the public `s3:GetObject` request.
6. Amazon S3 returns the HTML file.
7. The browser renders the webpage.

## Key AWS Concepts Learned

| AWS Service / Concept | What I Learned |
|---|---|
| Amazon S3 | Object storage for hosting website files and other data. |
| S3 Buckets | Containers used to store objects in Amazon S3. |
| Static Website Hosting | Enables S3 to serve static website content. |
| Block Public Access | Security controls that help prevent unintended public exposure. |
| Bucket Policies | JSON-based resource policies used to control access to S3 resources. |
| IAM Policy Elements | Understanding Principal, Effect, Action and Resource. |
| S3 Website Endpoint | The URL used to access an S3-hosted static website. |

## Important Security Considerations

Although public access was required for this exercise, publicly exposing an S3 bucket can introduce security risks.

For production environments, I would consider:

- Keeping the S3 bucket private.
- Using Amazon CloudFront to distribute website content.
- Configuring CloudFront Origin Access Control (OAC) to securely access the S3 bucket.
- Enabling HTTPS through CloudFront.
- Applying least-privilege access policies.
- Avoiding the storage of sensitive information in publicly accessible buckets.

**Additional learning:** S3 static website endpoints support HTTP but not HTTPS. CloudFront can provide HTTPS for production website deployments.

## Conclusion

This exercise gave me practical experience deploying a static website using Amazon S3 without provisioning or managing an EC2 instance or traditional web server.

I gained a better understanding of how object storage, static website hosting, bucket policies and public access configurations work together to make website content accessible over the internet.

It also reinforced the importance of balancing accessibility with security when deploying resources in AWS.

**Day 39 completed successfully!**

#100DaysOfAWS #KodeKloud #AWS #AmazonS3 #CloudComputing #DevOps #CloudEngineering #LearningInPublic
