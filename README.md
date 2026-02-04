# DMI Portfolio Website (Static HTML/CSS)

This repository contains a clean, professional-looking **static portfolio website** used in **DevOps Micro Internship (DMI)** Week 1 to practice:
- Linux basics
- Nginx hosting
- Deployment proof / ownership
- Production-style checks

✅ Students deploy this website on an Ubuntu VM using Nginx and keep it live for 24 hours.

---

## Who is this for?
- DMI students (beginner → intermediate)
- Anyone learning how to host a static site with Nginx on Linux

---

## What you will build
A portfolio-style website hosted on:
- **Ubuntu VM**
- **Nginx**
- Accessible via: `http://<public-ip>`

---

## Mandatory Ownership Proof (DMI Rule)
Before you deploy, you MUST edit the footer and add your details:

Original:

```html
<p>Crafted with <span>cloud</span> excellence by Pravin Mishra</p>
```

Add this line (example):

```html
<p><strong>Deployed by:</strong> DMI Cohort 2 | Rahul Sharma | Group 4 | Week 1 | 16-01-2026</p>
```

✅ This proof must be visible in your browser screenshot submission.

---

## How date is generated
The date was generated automatically

Added this line

```html
<p class="footer-credits">
  Pravin Mishra Portfolio v1.0 — Deployed on <span id="deployDate"></span> — By Emmanuel Adekiitan
</p>
```
Then added the following javascript

```java
<script>
  function setDeployDate() {
    const date = new Date();
    const options = { day: '2-digit', month: 'short', year: 'numeric' };
    
    // Formats date to "DD Mon YYYY" (e.g., 04 Feb 2026)
    const formattedDate = date.toLocaleDateString('en-GB', options);
    
    document.getElementById('deployDate').textContent = formattedDate;
  }

  // Run the function when the page loads
  window.onload = setDeployDate;
</script>
```

