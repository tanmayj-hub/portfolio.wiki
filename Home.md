<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># 🌐 Personal Cloud + AI Portfolio

Welcome to the docs for my **Cloud + DevOps + AI Portfolio**—a static site hosted on **AWS S3 + CloudFront** with HTTPS and fully automated CI/CD via **GitHub Actions (OIDC)**.

---

## 🔥 Overview

| Feature | Details |
|---------|---------|
| **Custom domain** | `cloudwithtanmay.com` |
| **Hosting** | Private S3 bucket (static-site hosting disabled) |
| **CDN / TLS** | CloudFront + ACM certificate (us-east-1) |
| **CI/CD** | GitHub Actions authenticated through an IAM OIDC role (no long-lived keys) |
| **Frontend** | React + SCSS (DeveloperFolio fork) |
| **UX** | Responsive design, Lucide-icon dark-mode toggle |

---

## 🚀 Tech Stack

| Area           | Tool / Service            |
|----------------|---------------------------|
| **Frontend**   | React 18, SCSS            |
| **Build**      | Node 20 LTS + npm         |
| **Hosting**    | AWS S3 (private)          |
| **CDN**        | AWS CloudFront            |
| **Certificate**| AWS ACM (us-east-1)       |
| **DNS**        | AWS Route 53              |
| **CI/CD**      | GitHub Actions + OIDC     |
| **Automation** | `cloudfront:create-invalidation` |

---

## 🛠️ Deployment Architecture

```text
GitHub (main branch)
        │
        ▼
GitHub Actions (OIDC-backed IAM role)
        │
        ├── Build React app
        ├── Sync build/ → S3 bucket
        └── Invalidate CloudFront cache
</code></pre>
<hr>
<h2>📦 Phase-by-Phase Setup</h2>
<h3>✅ Phase 1 — Local Development</h3>
<blockquote>
<p><strong>Prereqs:</strong> Git, Node 20 LTS, npm</p>
</blockquote>
<pre><code class="language-bash">git clone https://github.com/&lt;your-user&gt;/portfolio.git
cd portfolio
npm ci        # exact versions from lock-file
npm start     # http://localhost:3000
</code></pre>
<hr>
<h3>✅ Phase 2 — CI/CD with GitHub OIDC</h3>
<ol>
<li>
<p><strong>Private S3 bucket</strong> (Block Public Access ✔; no website hosting).</p>
</li>
<li>
<p><strong>CloudFront distribution</strong> — S3 bucket as origin; note <em>Distribution ID</em>.</p>
</li>
<li>
<p><strong>IAM role for GitHub OIDC</strong></p>
<ul>
<li>
<p>Trust policy: GitHub OIDC provider scoped to repo/branch.</p>
</li>
<li>
<p>Permissions: <code inline="">s3:PutObject</code>, <code inline="">s3:ListBucket</code>, <code inline="">cloudfront:CreateInvalidation</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>GitHub Actions workflow</strong></p>
<pre><code class="language-yaml">- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::&lt;acct&gt;:role/portfolio-ci
    aws-region: us-east-1

- run: npm ci
- run: npm run build
- run: aws s3 sync build/ s3://$S3_BUCKET --delete
- run: aws cloudfront create-invalidation \
       --distribution-id $CF_ID --paths '/*'
</code></pre>
</li>
</ol>
<hr>
<h3>✅ Phase 3 — Custom Domain + HTTPS</h3>

Step | Action
-- | --
3.1 | Register / transfer domain in Route 53
3.2 | Request ACM certificate (us-east-1) for apex + www.
3.3 | Attach cert & alternate domain names to CloudFront
3.4 | Add Route 53 A / AAAA Alias records → CloudFront


<hr>
<h2>📂 Key File Structure</h2>
<pre><code class="language-bash">portfolio/
├── public/
│   └── icons/                # Static assets
├── src/
│   ├── assets/
│   └── portfolio.js          # Personal config
├── .github/workflows/
│   └── deploy.yml            # CI/CD pipeline
├── env.example
├── package.json
└── README.md
</code></pre>
<hr>
<h2>📚 Detailed Runbooks &amp; How-To Guides</h2>
<p>Comprehensive step-by-step walkthroughs are hosted here:</p>
<blockquote>
<p><strong><a href="https://tanmayj-hub.github.io/cloud-how-to/">https://tanmayj-hub.github.io/cloud-how-to/</a></strong></p>
</blockquote>
<hr>
<h2>🧠 Key Takeaways</h2>
<ul>
<li>
<p>Secure, keyless CI/CD pipeline with GitHub OIDC</p>
</li>
<li>
<p>Automated CloudFront invalidations for zero-downtime updates</p>
</li>
<li>
<p>Custom domain &amp; TLS with ACM + Route 53</p>
</li>
<li>
<p>DevOps best-practice static-site deployment on AWS</p>
</li>
</ul>
<hr>
<h2>📬 Contact</h2>
<p><strong>Tanmay Jhunjhunwala</strong><br>
🌐 <a href="https://cloudwithtanmay.com/">https://cloudwithtanmay.com</a><br>
GitHub / LinkedIn : <strong>@tanmayj-hub</strong></p>
<pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>````markdown
# 🌐 Personal Cloud + AI Portfolio

Welcome to the docs for my **Cloud + AI Portfolio**—a static site hosted on **AWS S3 + CloudFront** with HTTPS and fully automated CI/CD via **GitHub Actions (OIDC)**.

---

## 🔥 Overview

| Feature | Details |
|---------|---------|
| **Custom domain** | `cloudwithtanmay.com` |
| **Hosting** | Private S3 bucket (static-site hosting disabled) |
| **CDN / TLS** | CloudFront + ACM certificate (us-east-1) |
| **CI/CD** | GitHub Actions authenticated through an IAM OIDC role (no long-lived keys) |
| **Frontend** | React + SCSS (DeveloperFolio fork) |
| **UX** | Responsive design, Lucide-icon dark-mode toggle |

---

## 🚀 Tech Stack

| Area           | Tool / Service            |
|----------------|---------------------------|
| **Frontend**   | React 18, SCSS            |
| **Build**      | Node 20 LTS + npm         |
| **Hosting**    | AWS S3 (private)          |
| **CDN**        | AWS CloudFront            |
| **Certificate**| AWS ACM (us-east-1)       |
| **DNS**        | AWS Route 53              |
| **CI/CD**      | GitHub Actions + OIDC     |
| **Automation** | `cloudfront:create-invalidation` |

---

## 🛠️ Deployment Architecture

```text
GitHub (main branch)
        │
        ▼
GitHub Actions (OIDC-backed IAM role)
        │
        ├── Build React app
        ├── Sync build/ → S3 bucket
        └── Invalidate CloudFront cache
```

---

## 📦 Phase-by-Phase Setup

### ✅ Phase 1 — Local Development

> **Prereqs:** Git, Node 20 LTS, npm

```bash
git clone https://github.com/<your-user>/portfolio.git
cd portfolio
npm ci        # exact versions from lock-file
npm start     # http://localhost:3000
```

---

### ✅ Phase 2 — CI/CD with GitHub OIDC

1. **Private S3 bucket** (Block Public Access ✔; no website hosting).
2. **CloudFront distribution** — S3 bucket as origin; note *Distribution ID*.
3. **IAM role for GitHub OIDC**

   * Trust policy: GitHub OIDC provider scoped to repo/branch.
   * Permissions: `s3:PutObject`, `s3:ListBucket`, `cloudfront:CreateInvalidation`.
4. **GitHub Actions workflow**

   ```yaml
   - uses: aws-actions/configure-aws-credentials@v4
     with:
       role-to-assume: arn:aws:iam::<acct>:role/portfolio-ci
       aws-region: us-east-1

   - run: npm ci
   - run: npm run build
   - run: aws s3 sync build/ s3://$S3_BUCKET --delete
   - run: aws cloudfront create-invalidation \
          --distribution-id $CF_ID --paths '/*'
   ```

---

### ✅ Phase 3 — Custom Domain + HTTPS

| Step    | Action                                                |
| ------- | ----------------------------------------------------- |
| **3.1** | Register / transfer domain in Route 53                |
| **3.2** | Request ACM certificate (us-east-1) for apex + `www.` |
| **3.3** | Attach cert & alternate domain names to CloudFront    |
| **3.4** | Add Route 53 A / AAAA *Alias* records → CloudFront    |

---

## 🎨 Design Highlights

* Responsive layout using Flexbox & Grid
* Animated splash screen on load
* **Dark / light theme** toggle (Lucide icons)
* Sections: Projects · Experience · Certifications · Contact

---

## 🔐 Security & Permissions

| Component          | Access Model                           |
| ------------------ | -------------------------------------- |
| **S3**             | Private; only CloudFront origin access |
| **GitHub Actions** | Temporary credentials via OIDC role    |
| **CloudFront**     | Public HTTPS endpoints (ACM cert)      |

---

## 📂 Key File Structure

```bash
portfolio/
├── public/
│   └── icons/                # Static assets
├── src/
│   ├── assets/
│   └── portfolio.js          # Personal config
├── .github/workflows/
│   └── deploy.yml            # CI/CD pipeline
├── env.example
├── package.json
└── README.md
```

---

## 📚 Detailed Runbooks & How-To Guides

Comprehensive step-by-step walkthroughs are hosted here:

> **[https://tanmayj-hub.github.io/cloud-how-to/](https://tanmayj-hub.github.io/cloud-how-to/)**

---

## 🧠 Key Takeaways

* Secure, keyless CI/CD pipeline with GitHub OIDC
* Automated CloudFront invalidations for zero-downtime updates
* Custom domain & TLS with ACM + Route 53
* DevOps best-practice static-site deployment on AWS

---

## 📬 Contact

**Tanmay Jhunjhunwala**
🌐 [https://cloudwithtanmay.com/](https://cloudwithtanmay.com)
GitHub / LinkedIn : **@tanmayj-hub**

```
```
