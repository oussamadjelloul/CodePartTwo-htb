# Progress Report

## What We've Found

### 1. Application Source Code
- Downloaded complete source via /download endpoint
- Flask application using:
  - js2py 0.74 for JavaScript execution
  - SQLAlchemy with SQLite database
  - Hardcoded secret key: `S3cr3tK3yC0d3PartTw0`
  - MD5 password hashing (no salt)

### 2. Vulnerabilities Identified

#### A. JS2PY Code Execution (PRIMARY TARGET)
- Endpoint: POST /run_code
- Takes JSON: `{"code": "javascript here"}`
- Uses `js2py.eval_js(code)` to execute user input
- Problem: js2py.disable_pyimport() prevents direct Python import access
- Status: **BLOCKED** - Cannot find working RCE payload yet

Attempted payloads:
- Constructor.constructor with __import__ - FAILED (not defined)
- Prototype pollution - FAILED (__import__ not accessible)
- Node.js process mocking - FAILED (just returns strings)
- Python __class__/__bases__ - FAILED (syntax errors or no access)

#### B. Flask Session Forgery (ALTERNATIVE ATTACK)
- Hardcoded secret key exposed in source code
- Can forge valid Flask session cookies
- Need to:
  1. Register account to get valid user_id
  2. Craft session cookie with known secret
  3. Access authenticated features

#### C. Weak Password Hashing (POST-EXPLOITATION)
- MD5 with no salt
- If we get database access, instant password cracking

### 3. Current Blockers

**JS2PY RCE Issue:**
The main challenge is that js2py.disable_pyimport() effectively blocks access to Python's `__import__` function from the JavaScript context. All standard RCE payloads rely on accessing Python builtins which aren't available.

**Need to find:**
- Alternative way to break js2py sandbox
- Different exploitation vector (SSTI, path traversal, etc.)
- Public exploit code for js2py 0.74 specifically

### 4. Next Steps

**Option 1: Continue JS2PY Research**
- Search for CVE-2024-28397 actual PoC code
- Test for SSTI if any user input is rendered in templates
- Check if there's a way to bypass disable_pyimport()
- Look for js2py version-specific exploits

**Option 2: Session Forgery Attack**
- Register account via /register
- Use flask-unsign or manual crafting with secret key
- Forge admin/privileged session
- Look for admin functionality or SQL injection

**Option 3: Enumerate More**
- Check for hidden endpoints
- Look for file upload functionality
- Test for path traversal in /download or other file operations
- Check if reviews endpoint exists on live server

### 5. Attack Preference

I recommend we try **Session Forgery (Option 2)** next because:
1. We have the secret key
2. It's a guaranteed working attack vector
3. May give us access to admin features or more attack surface
4. Can run in parallel with js2py research

Alternatively, we should search online for actual working js2py 0.74 exploits since many attempted payloads failed.
