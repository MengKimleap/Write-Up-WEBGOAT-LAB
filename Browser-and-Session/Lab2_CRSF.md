1. Root Cause

CSRF occurs when a web application does not properly verify whether an authenticated user intentionally submitted a request.

2. Evidence

![alt text](../Browser-and-Session/screenshots/Lab2.png)

I used Firefox Developer Tools to inspect the network activity.

4. What I Tried That Failed

During my initial attempt, the application displayed this message:

It appears your request is coming from the same host you are submitting to.

Reason: The request was detected as coming from the original host rather than an external source. Therefore, the lab did not accept this attempt as a successful CSRF demonstration.

5. Impact

An attacker could potentially trick an authenticated user into submitting unwanted reviews or comments without their knowledge.

6. Prevention

Developers should implement CSRF tokens and validate them on the server before accepting review submissions. SameSite cookies and Origin/Referer validation can also help reduce CSRF risks.

