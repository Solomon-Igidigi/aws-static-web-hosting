# Hosting a Static Website on Amazon S3

A hands-on AWS project demonstrating how to host a publicly accessible static website using Amazon S3 website hosting, a bucket policy, and an uploaded HTML document.

> Completed as Day 39 of the KodeKloud AWS challenge. The task was carried out using the AWS Management Console and the AWS client host.

## Project objectives

- Create an S3 bucket for website content.
- Enable S3 static website hosting.
- Configure `index.html` as the index document.
- Configure public read access for website objects as required by the exercise.
- Upload the supplied HTML file using the AWS client.
- Verify the website through the S3 website endpoint.

## Architecture and request flow

```mermaid
flowchart TD
    USER[Website visitor] -->|HTTP request| ENDPOINT[S3 static website endpoint]
    ENDPOINT --> S3[Amazon S3 bucket]
    S3 --> POLICY[Bucket policy permits s3:GetObject]
    S3 --> INDEX[index.html]
    INDEX -->|HTML response| USER
```

S3 serves the configured index document from the bucket. The bucket policy grants anonymous read access to objects so that visitors can retrieve the website content.

## AWS components

| Component | Purpose |
|---|---|
| Amazon S3 bucket | Stores the website's static files |
| Static website hosting | Serves the configured index document |
| Block Public Access | Controls whether public bucket/object access can be configured |
| Bucket policy | Grants public read access to website objects |
| AWS Management Console | Used to configure the bucket and hosting |
| AWS client host | Used to upload the supplied HTML file |

## Implementation

### 1. Create the S3 bucket

Created the bucket:

```text
nautilus-web-736088590
```

The bucket is the object-storage location for the static website files. The lab's AWS region was used.

### 2. Configure public access settings

For this exercise, disabled the bucket-level S3 Block Public Access settings and acknowledged the warning.

Disabling Block Public Access does not itself make objects public. It allows public access policies to take effect if the other applicable account- and bucket-level settings permit them.

**Security note:** This configuration was required for the public website endpoint exercise. Do not use it as a default setting for buckets that contain private or sensitive data.

### 3. Enable static website hosting

Under the bucket's **Properties** tab, enabled static website hosting and configured:

| Setting | Value |
|---|---|
| Static website hosting | Enabled |
| Hosting type | Host a static website |
| Index document | `index.html` |

The index document is the default page S3 returns for a request to the website root.

### 4. Add the bucket policy

Added a bucket policy to grant anonymous read access to objects in the website bucket:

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

#### Understanding the policy

| Element | Meaning |
|---|---|
| `Effect: Allow` | Allows the specified action |
| `Principal: *` | Applies to any requester, including anonymous visitors |
| `Action: s3:GetObject` | Allows retrieval of objects |
| `Resource` | Applies to objects inside this bucket |

This policy does not grant visitors permission to upload or delete objects. It is still public access: anyone who knows or discovers an object URL can retrieve that object.

### 5. Upload the website file

The supplied `index.html` file was located in the `/root/` directory on the AWS client host.

Uploaded the file to the bucket using the AWS client environment, then confirmed that `index.html` appeared in the S3 bucket's Objects tab.

The AWS CLI equivalent for uploading a local file is:

```bash
aws s3 cp /root/index.html s3://nautilus-web-736088590/index.html
```

This command is included as a reference for the upload operation; the task was completed using the AWS client host.

### 6. Verify the website

Opened the bucket's **Properties → Static website hosting** section and copied the displayed Bucket website endpoint.

Visited the endpoint in a browser and confirmed that the website was accessible.

S3 website endpoints serve content over HTTP. They do not directly provide HTTPS.

## How a website request is served

1. A visitor opens the S3 website endpoint.
2. S3 website hosting receives the HTTP request.
3. S3 resolves the default document configured as `index.html`.
4. S3 evaluates the applicable access permissions.
5. The bucket policy allows the anonymous `s3:GetObject` request.
6. S3 returns the HTML object to the browser.
7. The browser renders the page.

## Security considerations

This exercise intentionally creates a publicly readable bucket. That is appropriate only when the objects are meant to be public.

For a production static website, a stronger design is:

```mermaid
flowchart LR
    VISITOR[Visitor] -->|HTTPS| CF[Amazon CloudFront]
    CF -->|Origin access| OAC[Origin Access Control]
    OAC --> S3[Private S3 bucket]
```

Consider the following improvements:

- Keep S3 Block Public Access enabled and keep the bucket private.
- Use CloudFront with Origin Access Control (OAC) to access the S3 origin.
- Configure HTTPS using an appropriate CloudFront certificate.
- Apply least-privilege bucket policies that grant access only to the intended CloudFront distribution.
- Avoid storing secrets, personal data, or other sensitive files in website buckets.
- Enable logging and monitoring appropriate to the website's requirements.

CloudFront is recommended because the S3 website endpoint itself supports HTTP only. A private S3 REST origin with CloudFront OAC is a different configuration from using the S3 website endpoint as the origin.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Access denied | Check Block Public Access settings, bucket policy, and any account-level public-access restrictions |
| Website endpoint returns an error | Confirm static website hosting is enabled and the correct endpoint is being used |
| Index page is not displayed | Confirm the uploaded object is named exactly `index.html` and matches the index document setting |
| File is missing | Check the bucket and object key, then confirm the upload completed |
| Browser cannot load the page | Confirm the endpoint is the S3 website endpoint, not the bucket's ordinary object URL |

## Skills demonstrated

- Amazon S3 bucket configuration
- S3 static website hosting
- S3 Block Public Access settings
- Resource-based bucket policies
- Public object-read permissions
- AWS Management Console
- AWS client file upload
- Cloud security fundamentals

## Key learning

This project demonstrated that hosting a static website on S3 does not require provisioning or maintaining a web server. It also reinforced that public website access depends on multiple controls: website hosting configuration, public-access settings, and an appropriate bucket policy.

The most important production lesson is to distinguish a lab configuration that intentionally permits public object access from a production design that keeps the S3 bucket private and uses CloudFront OAC for secure content delivery.
