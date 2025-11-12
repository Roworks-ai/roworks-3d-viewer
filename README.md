# Roworks 3D Model Viewer

Secure 3D model viewer for Roworks team with Google OAuth authentication.

## Access

Visit: https://roworks-ai.github.io/roworks-3d-viewer/

Sign in with your @roworks.ai email to view models.

## Features

- Google OAuth authentication (restricted to @roworks.ai emails)
- Interactive 3D model viewing with Three.js
- 7 machine scenarios with multiple scan types
- CloudFront CDN for fast model loading
- Private S3 storage with time-limited signed URLs

## Team Members

Only users with @roworks.ai email addresses can access the 3D models.

All 5 team members can sign in and view models.

## Technology Stack

- **Frontend**: HTML, CSS, JavaScript, Three.js
- **Authentication**: Google OAuth 2.0
- **Backend**: AWS Lambda, API Gateway
- **Storage**: AWS S3 (private)
- **CDN**: AWS CloudFront with signed URLs
- **Hosting**: GitHub Pages

## Security

- S3 bucket is completely private
- CloudFront requires signed URLs (24h expiry)
- Lambda validates Google tokens server-side
- Email domain validation (@roworks.ai only)

---

Built with Claude Code
