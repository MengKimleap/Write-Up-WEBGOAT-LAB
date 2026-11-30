1. Cross-Site Request Forgery (CSRF)

Root Cause
The root cause of CSRF is that the server does not properly verify whether an incoming request was intentionally initiated by the authenticated user.

In this exercise, the user must already be logged in to WebGoat. The browser may automatically include the user's session cookie when sending a request to the website.

If the server does not implement proper CSRF protection, it may accept a request triggered from an external source as a legitimate request from the authenticated user.

2. Evidence

![alt text](../Browser-and-Session/screenshots//CSRF-Exercise.png)

The captured request was:

POST /WebGoat/csrf/basic-get-flag

The request included:

csrf=false&submit=Submit+Query

The server returned HTTP 200 OK, but the JSON response showed:

![alt text](../Browser-and-Session/screenshots/csrf-failed.png)

3. Why My Payload Works

My HTML payload successfully triggered a request to the WebGoat server from a separate host while I was authenticated.

The process was:

First, I logged in to WebGoat.

I created and executed an HTML form from an external source.

The browser sent the request to the WebGoat endpoint.

The server received and accepted the request.

WebGoat returned a successful response containing a numeric flag.

![alt text](../Browser-and-Session/screenshots/csrf-flag.png)

4. What I Tried That Failed
Attempt 1: I submitted the exercise and intercepted the request using Burp Suite.

Result: The server returned success: false and flag: null.

Reason: The request did not meet the external-source requirement of the exercise.

5. Impact
An attacker may trick an authenticated user into performing unwanted actions, such as changing account settings or modifyingkhemr  personal information.

6. Prevention
Developers should implement CSRF tokens and validate them on the server. They should also configure SameSite cookies and validate request origins.
