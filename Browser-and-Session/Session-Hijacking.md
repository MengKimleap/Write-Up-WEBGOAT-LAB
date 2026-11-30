WebGoat Hijack a Session

1. Root Cause 
The root cause of this vulnerability is insecure session ID generation. If the server generates session identifiers using predictable values or insufficient randomness, an attacker may be able to predict or obtain another user's session identifier.

2. Evidence

![alt text](../Browser-and-Session/screenshots/hijack-cookie1.png)

During the lab, I observed that the hijack-cookie value changed when I sent requests to the server. By comparing the cookie values, I noticed a predictable pattern in the generated values.

![alt text](../Browser-and-Session/screenshots/hijack-cookie2.png)

then examined the relationship between the values and identified that the ID increased by 2.

![alt text](../Browser-and-Session/screenshots/hijack-cookie3.png)


![alt text](../Browser-and-Session/screenshots/hijack-cookie4.png)

4. What I Tried That Failed

    My first attempt was to use the original hijack-cookie value. However, the server returned a failed response, and the attempt was unsuccessful.

5. Impact
 In a real-world scenario, an attacker who successfully hijacks another user's session may gain unauthorized access to that user's account without knowing their password. Depending on the application's permissions, the attacker could access private information or perform actions using the victim's account.


6. Prevention
    
    Developers should generate session IDs using a cryptographically secure random number generator to ensure they are unpredictable. They should also regenerate session IDs after authentication and invalidate sessions when users log out.