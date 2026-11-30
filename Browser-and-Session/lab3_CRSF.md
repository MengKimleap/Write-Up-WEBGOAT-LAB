CSRF and content-type
1. Root Cause 

The root cause of this vulnerability is that the server does not properly protect the API endpoint against Cross-Site Request Forgery (CSRF).

2. Evidence

used Burp Suite to intercept and inspect the HTTP request.

![alt text](../Browser-and-Session/screenshots/Lab3.png)

Changed Content-Type from application/json to text/plain.

Modified the Origin header.

Modified the Referer header.

![alt text](../Browser-and-Session/screenshots/Lab3-sucesss.png)

After sending the modified request, WebGoat accepted the request and returned a successful result.

What I Tried That Failed

During the testing process, I first examined the original request and its headers to understand how the endpoint processed the submitted message.

My initial attempts did not successfully complete the lab. I continued inspecting and modifying the request headers using Burp Suite.

After changing the Content-Type and testing the Origin and Referer values, I successfully received the flag.

Impact : An attacker could trick a logged-in user into sending an unwanted request. The server may process it using the user's session, potentially allowing unauthorized actions such as changing account information or submitting messages.

Prevention: 
Developers should implement CSRF tokens and validate the Origin header on the server side to verify that requests come from trusted sources. They should also configure the SameSite cookie attribute appropriately and never rely on Content-Type alone as CSRF protection.

