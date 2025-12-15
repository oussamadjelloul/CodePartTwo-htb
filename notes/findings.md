# CodePartTwo - 10.10.11.82
**Date:** 2025-12-15

## Initial Recon Summary

### Open Ports
- **22/tcp** - OpenSSH 8.2p1 Ubuntu 4ubuntu0.13
- **8000/tcp** - Gunicorn 20.0.4 (Python WSGI HTTP Server)

### Web Application (Port 8000)
- **Title:** Welcome to CodePartTwo
- **Tech Stack:** Python/Gunicorn 20.0.4, HTML5
- **Purpose:** Developer platform for writing, saving, and running JavaScript code
- **Key Features:**
  - User authentication (Login/Register)
  - Code execution capabilities (JavaScript)
  - Download app option
  - Open-source project

### Interesting Endpoints Discovered
- /login
- /register
- /download
- /static/css/styles.css
- /static/js/script.js

### Attack Surface Analysis
1. **Code Execution Platform** - HIGH PRIORITY
   - Advertises running JavaScript code
   - Potential for command injection, sandbox escape

2. **Authentication System**
   - Registration/Login functionality
   - Potential for auth bypass, SQLi, session issues

3. **File Download Feature**
   - /download endpoint - could leak source code or binaries

4. **Static Assets**
   - JS files may contain client-side logic or API endpoints

### Next Steps
- [ ] Enumerate all web directories (gobuster running)
- [ ] Test registration and login functionality
- [ ] Download the app from /download
- [ ] Analyze JavaScript files for API endpoints
- [ ] Test code execution functionality
- [ ] Check for common web vulns (SQLi, XSS, command injection)
