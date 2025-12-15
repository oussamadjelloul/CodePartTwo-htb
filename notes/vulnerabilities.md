# Critical Vulnerabilities Found

## 1. JS2PY REMOTE CODE EXECUTION (HIGH SEVERITY)
**File:** app.py, Line 96
```python
@app.route('/run_code', methods=['POST'])
def run_code():
    try:
        code = request.json.get('code')
        result = js2py.eval_js(code)  # VULNERABLE!
        return jsonify({'result': result})
```

**Details:**
- Version: js2py 0.74
- User input passed directly to js2py.eval_js()
- js2py.disable_pyimport() is called (line 8) but may not prevent all RCE
- Known CVEs exist for js2py allowing Python code execution from JavaScript

**Attack Vector:**
- POST to /run_code with malicious JavaScript payload
- Can potentially escape sandbox and execute Python code
- RCE as the web server user

## 2. WEAK PASSWORD HASHING (MEDIUM SEVERITY)
**File:** app.py, Line 41, 53
```python
password_hash = hashlib.md5(password.encode()).hexdigest()
```

**Details:**
- MD5 is cryptographically broken
- No salt used
- Easy to crack with rainbow tables
- If we find password hashes, instant crack

## 3. HARDCODED SECRET KEY (LOW SEVERITY)
**File:** app.py, Line 10
```python
app.secret_key = 'S3cr3tK3yC0d3PartTw0'
```

**Details:**
- Flask session secret key hardcoded in source
- Can forge session cookies
- Can impersonate any user if we know their user_id

## 4. DEBUG MODE ENABLED (INFO)
**File:** app.py, Line 104
```python
app.run(host='0.0.0.0', debug=True)
```

## Attack Plan

### Phase 1: Initial Access via JS2PY RCE
1. Research js2py 0.74 exploits
2. Create payload to escape sandbox
3. Execute system commands
4. Establish reverse shell

### Phase 2: Alternative - Session Forgery (if RCE fails)
1. Register account to get valid user_id
2. Use hardcoded secret key to forge admin session
3. Access privileged functionality

### Phase 3: Privilege Escalation
1. Enumerate system once we have shell
2. Check for SUID binaries, sudo rights, kernel exploits
3. Escalate to root
