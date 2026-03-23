# Adyodha Digital — Assignment Submission

## Digital Marketing Business Website | AWS EC2 + Nginx Deployment

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Website Structure](#2-website-structure)
3. [AWS EC2 Deployment Guide](#3-aws-ec2-deployment-guide-ubuntu--nginx)
4. [Performance Optimization](#4-performance-optimization)
5. [System Architecture](#5-system-architecture-explanation)
6. [macOS EC2 Instances](#6-macos-ec2-instances-explained)
7. [Final Submission Summary](#7-final-submission-summary)

---

## 1. Project Overview

**Website:** Adyodha Digital — a premium digital marketing agency website focused on lead generation and revenue growth for US-based businesses.

**Tech Stack:**
- Frontend: HTML5, CSS3, Vanilla JavaScript (single file — `index.html`)
- Web Server: Nginx on Ubuntu
- Cloud Platform: AWS EC2

**Key Features:**
- Fully responsive (mobile, tablet, desktop)
- Dark + light alternating sections for modern visual hierarchy
- Zero external dependencies — no frameworks, no CDN libraries
- Production-ready; works directly when served by Nginx

---

## 2. Website Structure

The `index.html` file contains these sections:

| Section           | Background | Description                                                        |
|-------------------|------------|--------------------------------------------------------------------|
| Navbar            | White      | Fixed top navigation with mobile hamburger menu                    |
| Hero              | Dark       | Bold headline about lead generation + revenue, stats, 2 CTAs       |
| Services          | Light      | 4 cards: Performance Marketing, Lead Gen, Paid Ads, CRO            |
| Why Choose Us     | Dark       | 6 differentiators: data-driven, ROI, US-focused, transparency, etc.|
| Testimonials      | Light      | 3 realistic client reviews with star ratings                       |
| Contact           | Light      | Contact info + form (name, email, message)                         |
| Footer            | Dark       | Brand info, quick links, service links, copyright                  |

---

## 3. AWS EC2 Deployment Guide (Ubuntu + Nginx)

### Step 1: Launch an EC2 Instance

1. Log in to the **AWS Management Console** → Go to **EC2**
2. Click **Launch Instance**
3. Configure:
   - **Name:** `adyodha-web-server`
   - **AMI:** Ubuntu Server 22.04 LTS (Free Tier eligible)
   - **Instance Type:** `t2.micro` (Free Tier)
   - **Key Pair:** Create a new key pair or select an existing one (download the `.pem` file)
   - **Security Group:** Allow the following inbound rules:
     - SSH (port 22) — Your IP only
     - HTTP (port 80) — Anywhere (0.0.0.0/0)
     - HTTPS (port 443) — Anywhere (0.0.0.0/0)
4. Click **Launch Instance**

### Step 2: Connect to the EC2 Instance

```bash
# Set correct permissions for the key file
chmod 400 your-key.pem

# SSH into the server
ssh -i your-key.pem ubuntu@<your-ec2-public-ip>
```

### Step 3: Install Nginx

```bash
# Update the system
sudo apt update && sudo apt upgrade -y

# Install Nginx
sudo apt install nginx -y

# Start and enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx

# Verify Nginx is running
sudo systemctl status nginx
```

At this point, visiting `http://<your-ec2-public-ip>` should show the default Nginx welcome page.

### Step 4: Upload the Website File

**Option A — Using SCP from your local machine:**
```bash
scp -i your-key.pem index.html ubuntu@<your-ec2-public-ip>:/tmp/
```
Then on the server:
```bash
sudo cp /tmp/index.html /var/www/html/index.html
```

**Option B — Paste directly using nano on the server:**
```bash
sudo nano /var/www/html/index.html
# Paste the entire index.html content, then save with Ctrl+O, Enter, Ctrl+X
```

### Step 5: Configure Nginx

The default Nginx config works for a single static site, but here's a clean configuration:

```bash
sudo nano /etc/nginx/sites-available/default
```

Replace the contents with:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }

    # Enable gzip compression
    gzip on;
    gzip_types text/plain text/css application/javascript text/html;
    gzip_min_length 256;

    # Cache static assets
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

### Step 6: Test and Restart Nginx

```bash
# Test the configuration is valid
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

### Step 7: Verify Deployment

Open a browser and navigate to:
```
http://<your-ec2-public-ip>
```

You should see the Adyodha Digital website live.

---

## 4. Performance Optimization

### 4.1 CDN (Content Delivery Network)

**What:** A CDN caches your website on servers worldwide so users get content from the nearest server.

**How to set up with AWS CloudFront:**
1. Go to **CloudFront** in AWS Console → Create Distribution
2. Set the **Origin Domain** to your EC2 public DNS
3. Configure: Redirect HTTP to HTTPS, enable compression
4. Deploy — CloudFront provides a `*.cloudfront.net` URL
5. Optionally point your custom domain to CloudFront via Route 53

**Result:** Reduces latency for global users from 200-500ms to under 50ms.

### 4.2 Caching Strategy

| Layer          | What Gets Cached             | TTL     |
|----------------|------------------------------|---------|
| Browser        | HTML, CSS, JS, images        | 30 days |
| Nginx (gzip)   | Compressed text responses    | Per req |
| CloudFront CDN | All static assets            | 24 hrs  |

The Nginx config above already enables browser caching and gzip compression.

### 4.3 Frontend Design Optimizations Applied

- **Single HTML file** — eliminates extra HTTP requests
- **Internal CSS/JS** — no external file fetches, no render-blocking resources
- **No external libraries or fonts** — uses system font stack (`Segoe UI`, `system-ui`)
- **Minimal JavaScript** — only ~30 lines for nav toggle, form, and smooth scroll
- **CSS transitions** instead of JS animations — GPU-accelerated, smoother
- **Semantic HTML** — better for accessibility and SEO
- **Responsive design** — single CSS with media queries, no duplicate code

**Expected Performance:**
- Page weight: ~15 KB (single file, no images)
- First Contentful Paint: < 0.5s
- Lighthouse score: 95+ on all metrics

---

## 5. System Architecture Explanation

### 5.1 Architecture Diagram (Simplified)

```
User (Browser)
     │
     ▼
[AWS CloudFront CDN] ← Optional, for global caching
     │
     ▼
[AWS EC2 Instance - Ubuntu]
     │
     ├── Nginx Web Server (Port 80/443)
     │      │
     │      └── /var/www/html/index.html ← Static Website
     │
     └── Security Group (Firewall rules)
```

### 5.2 Frontend Layer

- **Technology:** Pure HTML5 + CSS3 + Vanilla JavaScript
- **Responsibility:** Renders the user interface, handles form interactions, provides responsive layout
- **Delivery:** Served as a static file by Nginx — no server-side rendering needed
- **Optimization:** All code is in a single file to minimize HTTP round-trips

### 5.3 Backend Layer (Basic)

For this static website, there is no traditional backend application server. However:

- **Nginx acts as the backend**: It receives HTTP requests, looks up the file on disk, and serves it
- **Form handling**: Currently handled client-side (shows a confirmation message). In production, you would add:
  - A simple API (Node.js, Python Flask, or AWS Lambda) to receive form data
  - Email notification via AWS SES
  - Data storage in a database (RDS/DynamoDB)

### 5.4 AWS Infrastructure

| Component       | Role                                                   |
|-----------------|--------------------------------------------------------|
| EC2             | Virtual server running Ubuntu + Nginx                  |
| Security Group  | Firewall — allows only HTTP (80), HTTPS (443), SSH (22)|
| Elastic IP      | Static public IP so the address doesn't change         |
| CloudFront      | CDN for caching and global delivery (optional)         |
| Route 53        | DNS management for custom domains (optional)           |
| ACM             | Free SSL/TLS certificates for HTTPS (optional)         |

### 5.5 Scalability

| Strategy             | How It Works                                              |
|----------------------|-----------------------------------------------------------|
| Vertical Scaling     | Upgrade the EC2 instance (t2.micro → t3.large, etc.)     |
| Horizontal Scaling   | Add more EC2 instances behind an Application Load Balancer|
| Auto Scaling Group   | Automatically adds/removes instances based on traffic     |
| CloudFront CDN       | Offloads traffic so EC2 handles fewer direct requests     |
| S3 Static Hosting    | Move static websites entirely to S3 for infinite scaling  |

### 5.6 Security

| Measure               | Implementation                                          |
|------------------------|---------------------------------------------------------|
| Firewall               | AWS Security Groups restricting inbound traffic         |
| SSH Access             | Key-pair authentication only, no passwords              |
| HTTPS                  | SSL/TLS via AWS ACM + CloudFront or Let's Encrypt       |
| OS Updates             | Regular `apt update && apt upgrade`                     |
| Principle of Least Privilege | IAM roles with minimal permissions               |
| Input Validation       | Client-side form validation with `required` attributes  |

---

## 6. macOS EC2 Instances Explained

### What Are macOS EC2 Instances?

AWS offers macOS as an operating system option on EC2, allowing developers to run macOS in the cloud. This is primarily used for building, testing, and signing iOS and macOS applications.

### How They Work

1. **Dedicated Hosts:** macOS EC2 instances run exclusively on **AWS Dedicated Hosts** — physical Mac hardware (Mac mini with Apple Silicon or Intel) that is allocated entirely to your AWS account. This is required by Apple's licensing agreement, which does not permit macOS to run on shared (multi-tenant) hardware.

2. **Instance Types:**
   - `mac1.metal` — Intel-based Mac mini (x86_64)
   - `mac2.metal` — Apple M1-based Mac mini (arm64)
   - `mac2-m2.metal` — Apple M2-based Mac mini (arm64)
   - `mac2-m2pro.metal` — Apple M2 Pro-based Mac mini (arm64)

3. **How to Launch:**
   - First, allocate a **Dedicated Host** for the `mac1` or `mac2` host family in the EC2 console
   - Then launch an instance on that dedicated host using a macOS AMI
   - Connect via SSH (or VNC for GUI access)

4. **Minimum Allocation:** Apple's EULA requires a minimum **24-hour allocation period** for the Dedicated Host. You cannot release the host before 24 hours.

5. **Pricing:** You pay for the Dedicated Host by the hour (no per-instance charge). Costs are higher than Linux instances because of the dedicated physical hardware — typically $6-7/hour for Intel, and similar for Apple Silicon.

### Key Use Cases

- **iOS/macOS App Development:** Build and compile Xcode projects in CI/CD pipelines
- **iOS App Testing:** Run XCTest and XCUITest suites
- **App Signing & Notarization:** Sign apps with Apple Developer certificates
- **CI/CD Pipelines:** Integrate with Jenkins, GitHub Actions, or GitLab CI for automated builds

### Why Not Used for This Project

This project uses a standard **Ubuntu Linux EC2 instance** (`t2.micro`) because:
- We're hosting a static website, not building iOS/macOS apps
- Linux instances are significantly cheaper and available in the Free Tier
- Nginx runs natively on Linux with excellent performance
- macOS EC2 is specialized for Apple development workflows, not web serving

---

## 7. Final Submission Summary

### Assignment: Digital Marketing Business Website — AWS EC2 Deployment

**Student:** Anuj Kumar

**Project:** Adyodha Digital — a modern, responsive business website for a digital marketing agency specializing in performance marketing, lead generation, paid advertising, and conversion optimization.

---

**Development Approach:**

This website was designed and developed with the assistance of **AI-powered tools (GitHub Copilot / AI coding assistant)**. The AI was used to:
- Generate production-quality HTML, CSS, and JavaScript code
- Structure the website sections following modern web design best practices
- Create optimized, responsive layouts without external dependencies
- Draft deployment documentation and technical architecture explanations

**All code was reviewed, validated, and the AI-generated output was verified for correctness, security, and completeness.**

---

**Technical Highlights:**

- **Single-File Architecture:** The entire website is contained in one `index.html` file with internal CSS and JavaScript — no build tools, no package managers, no external dependencies
- **Production-Ready:** Can be deployed directly on any Nginx web server with zero configuration changes
- **Performance:** Lightweight (~15 KB), uses system fonts, no render-blocking resources, CSS-only animations
- **Responsive Design:** Fully responsive across mobile, tablet, and desktop breakpoints
- **Clean Code:** Semantic HTML5, organized CSS with clear section comments, minimal vanilla JavaScript

---

**Deployment:**

- **Platform:** AWS EC2 (Ubuntu 22.04 LTS, t2.micro — Free Tier)
- **Web Server:** Nginx with gzip compression and browser caching enabled
- **Architecture:** Follows scalable AWS patterns — can be extended with CloudFront CDN, Auto Scaling, Load Balancers, and S3 as the application grows

---

**Architecture Principles Applied:**

| Principle        | Implementation                                        |
|------------------|-------------------------------------------------------|
| Simplicity       | Single-file static site, no over-engineering          |
| Scalability      | AWS infrastructure supports vertical & horizontal scaling |
| Performance      | Gzip, caching, CDN-ready, minimal payload             |
| Security         | Security Groups, SSH key auth, HTTPS-ready via ACM    |
| Maintainability  | Clean, well-structured code with clear documentation  |

---

**Files Included:**

| File              | Description                                          |
|-------------------|------------------------------------------------------|
| `index.html`      | Complete website (HTML + CSS + JS in one file)       |
| `ASSIGNMENT.md`   | This document — full deployment guide & documentation|

---

*This assignment demonstrates practical understanding of frontend web development, cloud infrastructure (AWS EC2), web server configuration (Nginx), performance optimization, and scalable system architecture.*
