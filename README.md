# Deploy Static Website on AWS 

[![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20CloudFront-orange?style=flat-square&logo=amazon-aws)](https://aws.amazon.com/)
[![Project Status](https://img.shields.io/badge/status-completed-success?style=flat-square)](https://github.com/eaamankwah/deploy-static-website-on-aws)
[![Udacity](https://img.shields.io/badge/nanodegree-Cloud%20DevOps%20Engineer-blue?style=flat-square)](https://www.udacity.com/)
[![Website](https://img.shields.io/badge/website-live-brightgreen?style=flat-square)](http://my-126016128427-bucket.s3-website.us-east-2.amazonaws.com/)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Report](https://img.shields.io/badge/report-Word%20(.docx)-2B579A?style=flat-square&logo=microsoft-word)](report/AWS_Static_Website_Report.docx)

> **A comprehensive demonstration of cloud infrastructure expertise: deploying scalable static websites on AWS using S3 and CloudFront CDN for global content delivery.**

>  **Full project report:** [AWS_Static_Website_Report.pdf](report/AWS_Static_Website_Report.pdf) documents the problem, solution, architecture, step-by-step implementation, testing, results, value, and limitations, with screenshot evidence for every stage.

##  Project Overview

This project showcases **professional cloud architecture skills** by implementing a complete static website hosting solution on Amazon Web Services. The deployment demonstrates modern DevOps practices, cloud-native design patterns, and performance optimization techniques using AWS managed services.

###  Learning Objectives Achieved

✅ **Cloud Infrastructure Design**: Architected scalable static hosting solution
✅ **AWS Services Integration**: Implemented S3 + CloudFront architecture
✅ **Performance Optimization**: Global CDN deployment for low-latency access
✅ **Security Best Practices**: Proper IAM policies and public access controls
✅ **Cost Optimization**: Serverless architecture with pay-per-use model

##  Table of Contents

* [Project Report](#project-report)
* [Architecture Overview](#architecture-overview)
* [Technologies & Services](#technologies--services)
* [Website Features](#website-features)
* [Implementation Guide](#implementation-guide)
* [AWS Configuration](#aws-configuration)
* [Performance & Security](#performance--security)
* [Access Methods](#access-methods)
* [Project Structure](#project-structure)
* [Screenshots](#screenshots)
* [Best Practices](#best-practices)
* [Troubleshooting](#troubleshooting)

##  Project Report

The complete write-up for this project is in **[`report/AWS_Static_Website_Report.docx`](report/AWS_Static_Website_Report.docx)** (about 39 pages, 19 figures, 19 tables). It is built from the starter website files and the screenshots in this repository.

| Report Section | What it covers |
|----------------|----------------|
| 1. Executive Summary | Headline outcome and key deployment facts |
| 2. Problem Statement | Hosting, availability, performance, and security needs |
| 3. Solution Statement | S3 + bucket policy + CloudFront, and alternatives considered |
| 4. Dataset | Measured starter package (1,629 files, about 14.7 MB) and evidence files |
| 5. Architecture | Component diagram and cache hit/miss request flow |
| 6.1 to 6.5 | Bucket creation, bucket policy, static hosting, CloudFront, browser access |
| 7. Testing | 14 test cases (10 evidenced as passing, 4 recommended follow-ups) |
| 8. Results | Rubric compliance and comparison of the three access paths |
| 9. Value Statement | Operational, financial, security, and educational value |
| 10. Limitations | Public bucket, HTTP-only origin, missing error page, no monitoring |
| 11. Conclusion | Outcomes and next steps |
| 12. References | AWS and framework documentation |

**Key findings from the report**

* All six rubric criteria are met and supported by screenshots.
* The same page renders through the S3 website endpoint (HTTP), the S3 object URL (HTTPS), and the CloudFront domain (HTTPS).
* The S3 website endpoint is flagged *Not Secure* by the browser, while the CloudFront domain shows a padlock.
* The public bucket is a deliberate trade-off required by the activity. The report recommends a private bucket with Origin Access Control for production.

##  Architecture Overview

### Cloud Architecture Diagram

```mermaid
graph TB
    subgraph "Global Users"
        U1[User - US]
        U2[User - Europe]
        U3[User - Asia]
    end
    
    subgraph "AWS Global Infrastructure"
        subgraph "CloudFront CDN"
            CF[CloudFront Distribution<br/>d2dfbe4ff56qly.cloudfront.net]
            E1[Edge Location - US]
            E2[Edge Location - EU]
            E3[Edge Location - APAC]
        end
        
        subgraph "US-East-2 Region"
            S3[S3 Bucket<br/>Static Website Hosting<br/>my-126016128427-bucket]
            IAM[IAM Policies<br/>Bucket Permissions]
        end
    end
    
    U1 --> E1
    U2 --> E2
    U3 --> E3
    E1 --> CF
    E2 --> CF
    E3 --> CF
    CF --> S3
    IAM --> S3
    
    style CF fill:#ff9900
    style S3 fill:#3f8624
    style IAM fill:#ff4b4b
```

### Infrastructure Components

| Component | Service | Purpose | Configuration |
|-----------|---------|---------|---------------|
| **Storage** | Amazon S3 | Static file hosting | Public bucket with website hosting |
| **CDN** | CloudFront | Global content delivery | Edge locations worldwide |
| **Security** | IAM Policies | Access control | Bucket policy for public read |
| **DNS** | Route 53 (Optional) | Domain management | Custom domain routing |

## 🛠️ Technologies & Services

### Core AWS Services

#### **Amazon S3 (Simple Storage Service)**
*  **Object Storage**: Scalable storage for static web assets
*  **Website Hosting**: Built-in static website hosting capabilities
*  **Access Control**: Granular permissions and bucket policies
*  **Cost Effective**: Pay-per-use pricing model

#### **Amazon CloudFront**
*  **Global CDN**: 200+ edge locations worldwide
*  **Performance**: Low-latency delivery from edge caches
*  **Security**: SSL/TLS encryption and DDoS protection
*  **Analytics**: Real-time metrics and logging

### Technology Stack

```
Frontend Technologies:
├── HTML5          # Semantic markup and structure
├── CSS3           # Styling and responsive design
├── JavaScript     # Interactive functionality
└── Media Assets   # Images, fonts, and multimedia

Cloud Infrastructure:
├── AWS S3         # Static file storage and hosting
├── CloudFront     # Content delivery network
├── IAM            # Identity and access management
└── Route 53       # DNS management (optional)
```

##  Website Features

### Travel Blog

The deployed static website is a **Travel Blog** home page ("Udacity's School of Cloud Computing") built on the Clean Blog theme and Bootstrap:

#### **Content**
*  **Hero Header**: Full-width background image with the title *Travel Blog*
*  **Post Previews**: Four blog post previews dated July to September 2019
*  **Navigation**: Home, About, Post, and Contact links
*  **Footer**: Social icon links

#### **Technical Features**
*  **Responsive Design**: Bootstrap grid layout for different screen sizes
*  **Static Assets Only**: HTML, CSS, JavaScript, fonts, and one image, with no server-side code
*  **CDN Delivery**: Pages cached at CloudFront edge locations

> Only the home page exists in the starter files. The `post.html` page that the post links point to is not included (see the report's Limitations section).

##  Implementation Guide

### Prerequisites

* AWS Account with appropriate permissions
* Basic understanding of cloud services
* Familiarity with AWS Console and CLI

### Step-by-Step Deployment

#### **Phase 1: S3 Bucket Setup**

1. **Create S3 Bucket**
   ```bash
   aws s3 mb s3://my-126016128427-bucket --region us-east-2
   ```

2. **Configure Public Access**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AddPerm",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::my-126016128427-bucket/*"
       }
     ]
   }
   ```

3. **Enable Static Website Hosting**
   - Index document: `index.html`
   - Error document: `error.html`

#### **Phase 2: Content Upload**

```bash
# Upload website files
aws s3 sync ./website s3://my-126016128427-bucket --delete

# Verify upload
aws s3 ls s3://my-126016128427-bucket --recursive
```

#### **Phase 3: CloudFront Distribution**

1. **Create Distribution**
   * Origin domain name: paste the **S3 static website endpoint** (`my-126016128427-bucket.s3-website.us-east-2.amazonaws.com`), do not pick the bucket from the drop-down list
   * Enable Origin Shield: **No** (default)
   * Default cache behavior: default settings
   * Cache key and origin requests: default settings

2. **Verify**
   * Wait for the distribution status to show **Enabled**
   * Open `https://d2dfbe4ff56qly.cloudfront.net/` in a browser

> Details and screenshots for each phase are in the [project report](report/AWS_Static_Website_Report.docx), sections 6.1 to 6.5.

##  AWS Configuration

### S3 Bucket Configuration

#### **Bucket Properties**
```yaml
Bucket Name: my-126016128427-bucket
Region: us-east-2 (Ohio)
Website Hosting: Enabled
Index Document: index.html
Error Document: error.html
Public Access: Enabled
```

#### **Bucket Policy**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AddPerm",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-126016128427-bucket/*"
    }
  ]
}
```

### CloudFront Configuration

#### **Distribution Settings**
```yaml
Distribution ID: E23KVT6DD262I5
Domain Name: d2dfbe4ff56qly.cloudfront.net
Origin Domain: my-126016128427-bucket.s3-website.us-east-2.amazonaws.com  # S3 website endpoint
Origin Shield: Disabled
Cache Behavior: Default settings
Cache Key and Origin Requests: Default settings
Alternate Domain Names: None
Status: Enabled
```

#### **Caching Notes**
* **TTL**: CloudFront's default (24 hours) applies when the origin sends no cache headers
* **Invalidation**: Create an invalidation (for example `/index.html`) after updating a file
* **Origin protocol**: The S3 website endpoint is HTTP only, so the CloudFront to S3 hop is not encrypted

##  Performance & Security

### Observed Access Behavior

| Observation | S3 Website Endpoint | S3 Object URL | CloudFront |
|-------------|---------------------|---------------|------------|
| **Browser indicator** | Not Secure | Padlock | Padlock |
| **Protocol** | HTTP | HTTPS | HTTPS |
| **File name needed in URL** | No | Yes (`/index.html`) | No |
| **Content rendered** | Full page | Full page | Full page |
| **Edge caching** | No | No | Yes |

> No timing measurements were captured during the activity, so no load-time figures are claimed. See test cases T11 to T14 in the report for recommended follow-up tests.

### Security Measures

#### **Access Control**
* ✅ **Read Only**: The bucket policy allows only `s3:GetObject`, with no list, write, or delete rights
* ✅ **HTTPS for Visitors**: Available through the CloudFront domain
* ⚠️ **Public Bucket**: Required by the S3 website endpoint, so nothing sensitive may be stored in it
* 🔜 **Origin Access Control**: Recommended hardening (private bucket, CloudFront-only access), not implemented in this project

#### **Monitoring & Logging** (recommended, not configured)
*  **Access Logs**: S3 and CloudFront logging
*  **CloudWatch Metrics**: Request and error monitoring
*  **Cost Monitoring**: Budget alerts

##  Access Methods

The deployed website is accessible through **three distinct endpoints**, each serving different use cases:

### 1. CloudFront CDN (Recommended)
```
 URL: https://d2dfbe4ff56qly.cloudfront.net/
 Performance: Global edge locations
 Security: SSL/TLS encryption
 Analytics: Detailed metrics available
```

### 2. S3 Website Endpoint
```
 URL: http://my-126016128427-bucket.s3-website.us-east-2.amazonaws.com/
 Location: US-East-2 region only
 Performance: Direct S3 access
 Use Case: Development and testing
```

### 3. S3 Object URL
```
 URL: https://my-126016128427-bucket.s3.us-east-2.amazonaws.com/index.html
 Type: Direct object access
 Security: AWS standard SSL
 Use Case: API integrations
```

##  Project Structure

```
deploy-static-website-on-aws/
├── README.md                           # Project documentation
├── report/
│   └── AWS_Static_Website_Report.pdf # Full project report
├── screenshots/                        # Implementation screenshots
│   ├── S3-product-page.png            # S3 service overview
│   ├── cf-product.png                 # CloudFront service overview
│   ├── aws-bucket.png                 # S3 bucket creation
│   ├── bucket-uploads.png             # File upload verification
│   ├── bucket-policy.png              # Bucket policy configuration
│   ├── bucket-config.png              # Website hosting settings
│   ├── bucket-endpoint.png            # Website endpoint generation
│   ├── domain-name-distribution.png   # CloudFront distribution
│   ├── cf-dn-rending.png             # CloudFront website access
│   ├── s3-object-url.png             # S3 object URL access
│   └── ws-endpoint.png               # Website endpoint access
└── website/                           # Static website files (starter code)
    ├── index.html                     # Main landing page
    ├── css/                          # Clean Blog stylesheets
    ├── img/                          # Hero background image
    └── vendor/                       # Bootstrap, jQuery, Font Awesome
```

##  Screenshots

> Each screenshot is explained in context in the [project report](report/AWS_Static_Website_Report.docx).

### AWS Service Overview

<div align="center">

#### S3 Product Page
![S3 Product Page](screenshots/S3-product-page.png)
*Amazon S3 service overview showing object storage capabilities*

#### CloudFront Product Page
![CloudFront Product](screenshots/cf-product.png)
*Amazon CloudFront CDN service overview and global infrastructure*

</div>

### Implementation Steps

<div align="center">

#### S3 Bucket Creation
![AWS Bucket](screenshots/aws-bucket.png)
*Successful S3 bucket creation with unique naming*

#### Content Upload
![Bucket Content](screenshots/bucket-uploads.png)
*Website files uploaded to S3 bucket*

#### Bucket Policy Configuration
![Bucket Policy](screenshots/bucket-policy.png)
*JSON bucket policy for public read access*

</div>

### Configuration & Deployment

<div align="center">

#### Website Hosting Settings
![Bucket Configuration](screenshots/bucket-config.png)
*S3 static website hosting configuration*

#### CloudFront Distribution
![CloudFront Domain](screenshots/domain-name-distribution.png)
*CloudFront distribution with global domain name*

</div>

### Live Website Access

<div align="center">

#### CloudFront Access
![CloudFront Rendering](screenshots/cf-dn-rending.png)
*Website accessed through CloudFront CDN*

#### S3 Object URL Access
![S3 URL Rendering](screenshots/s3-object-url.png)
*Direct S3 object URL access*

#### Website Endpoint Access
![Website Rendering](screenshots/ws-endpoint.png)
*S3 website endpoint access*

</div>

##  Best Practices Implemented

### Cloud Architecture
* ✅ **Separation of Concerns**: CDN layer separate from storage
* ✅ **Scalability**: Managed services that scale without manual capacity planning
* ✅ **Cost Optimization**: Serverless architecture with usage-based pricing
* ✅ **Durability**: S3 stores objects redundantly

### Security
* ✅ **Least Privilege (within a public site)**: Read-only `s3:GetObject` policy
* ✅ **Encryption in Transit for Visitors**: HTTPS through CloudFront
* ✅ **Public Access Control**: Single, short bucket policy statement
* 🔜 **Next Step**: Private bucket with Origin Access Control

### Performance
* ✅ **Global CDN**: Edge locations for reduced latency
* ✅ **Caching Strategy**: CloudFront default TTL settings
* ✅ **Minified Assets**: Starter theme ships minified CSS

##  Troubleshooting

### Common Issues & Solutions

#### **Access Denied Errors**
```bash
# Check bucket policy
aws s3api get-bucket-policy --bucket my-126016128427-bucket

# Verify public access settings
aws s3api get-public-access-block --bucket my-126016128427-bucket
```

#### **CloudFront Caching Issues**
```bash
# Create cache invalidation
aws cloudfront create-invalidation \
  --distribution-id E23KVT6DD262I5 \
  --paths "/*"
```

#### **Website Not Loading**
* Verify index.html exists in root directory
* Check bucket policy allows public read access
* Ensure static website hosting is enabled
* Validate CloudFront distribution status

### Performance Optimization

#### **Cache Headers**
```html
<!-- Add cache headers for better performance -->
<meta http-equiv="Cache-Control" content="public, max-age=31536000">
```

#### **Asset Optimization**
* Minify CSS and JavaScript files
* Compress images to appropriate formats
* Use WebP format for modern browsers
* Implement lazy loading for images

##  Skills Demonstrated

### Cloud Infrastructure
* **AWS Service Integration**: S3, CloudFront, bucket policies
* **Endpoint Selection**: Matching S3 website and REST endpoints to CloudFront origin types
* **CDN Configuration**: Origin, cache behavior, and invalidation concepts
* **Cost Management**: Serverless, usage-based architecture design

### DevOps Practices
* **Verification**: Testing through three access paths with screenshot evidence
* **Security Review**: Understanding public versus private bucket trade-offs
* **Documentation**: Full [project report](report/AWS_Static_Website_Report.docx) with architecture diagrams and test cases

### Web Technologies
* **Static Site Architecture**: HTML, CSS, and JavaScript served without a server
* **Responsive Design**: Bootstrap-based layout

##  Future Enhancements

### Priority Improvements (from the report)
*  **Private Bucket with Origin Access Control**: Remove direct public access to S3
*  **Custom Error Page**: Upload `error.html` (configured but not present in the bucket)
*  **Logging and Monitoring**: S3 and CloudFront access logs, CloudWatch
*  **Performance Tests**: Capture `X-Cache` headers and latency measurements

### Advanced Features
*  **Custom Domain**: Route 53 DNS configuration
*  **SSL Certificate**: AWS Certificate Manager integration
*  **Analytics**: Google Analytics and AWS CloudWatch insights
*  **CI/CD Pipeline**: Automated deployment with GitHub Actions

### Scalability Improvements
*  **Multi-Region**: Global content replication
*  **Progressive Web App**: Service worker implementation
*  **Search Functionality**: Elasticsearch integration
*  **Dynamic Features**: Lambda@Edge for server-side functionality

##  References & Resources

### Project Documentation
* [Project Report (Word)](report/AWS_Static_Website_Report.pdf)

### Official Documentation
* [AWS S3 Static Website Hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
* [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
* [IAM Policies and Permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)

### Learning Resources
* [Udacity Cloud DevOps Engineer Nanodegree](https://www.udacity.com/)
* [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
* [AWS Solutions Library](https://aws.amazon.com/solutions/)

### Community Support
* [AWS Community Forums](https://forums.aws.amazon.com/)
* [Stack Overflow - AWS](https://stackoverflow.com/questions/tagged/amazon-web-services)
* [Reddit - AWS](https://reddit.com/r/aws)

---

<div align="center">

##  Project Achievements

✅ **Successfully deployed** scalable static website on AWS  
✅ **Implemented** global CDN for optimal performance  
✅ **Configured** security best practices and access controls  
✅ **Demonstrated** cloud architecture and DevOps expertise  

**[ View Live Website](http://my-126016128427-bucket.s3-website.us-east-2.amazonaws.com/)** 
• **[ CloudFront Performance](https://d2dfbe4ff56qly.cloudfront.net/)**

**[ Read the Report](report/AWS_Static_Website_Report.pdf)**

**[⬆ Back to Top](#deploy-static-website-on-aws-️)**

*Showcasing cloud infrastructure expertise through practical AWS implementation* ☁️

</div>
