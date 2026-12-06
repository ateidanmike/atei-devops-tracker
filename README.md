# Atei Devops Certification Progress Tracker

A single-page tool for applicants working through the Atei Devops Certification Curriculum (Performance Marketing + SEO).

## What it does

- Lists all 54 free certifications across 11 categories, with provider links and estimated study hours
- Tracks each certification as Not started, In progress or Completed, with date earned and certificate ID or verification link
- Checks progress against the joining rules: 15 certificates, all 6 core certificates and all 11 categories
- Recommends certifications for the applicant's role (SEO, Paid Ads, Social Media, Email & Retention, Analytics, Content & Web)
- Tracks the optional Kenya-focused modules and the practical assessment status
- Generates a branded progress report as a PDF, a CSV export and a copyable text summary

## How to use

Open `index.html` in a browser, or publish it with GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

Progress is saved in the browser on that device (localStorage). Clearing browser data or switching devices starts a fresh tracker, so applicants should download their PDF report regularly.

## Tech

Plain HTML, CSS and JavaScript in one file. PDF reports use [jsPDF](https://github.com/parallax/jsPDF) and [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable), loaded from cdnjs only when a report is downloaded.

---

Atei Devops · [ateidevops.co.ke](https://ateidevops.co.ke) · Nairobi, Kenya
