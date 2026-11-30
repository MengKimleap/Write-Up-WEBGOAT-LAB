Spoofing an Authentication Cookie

1. Root Cause
The server uses predictable, unsigned Base64-encoded strings for the spoof_auth cookie instead of cryptographically random session tokens, blindly trusting client-side cookie values without verifying integrity.

2. Evidence

![alt text](../Browser-and-Session/screenshots//autehentication.png)


3. Why My Payload Works

    Logged in as webgoat and admin to capture two spoof_auth cookies in Burp Proxy.

Decoded both cookies in Burp Decoder (Base64) and compared them, discovering a static prefix/suffix combined with the reversed username (taogbew / nimda).


![alt text](../Browser-and-Session/screenshots//Decorder.png)

Replaced the reversed username with mot (tom reversed), encoded it back to Base64, and sent it in Burp Repeater to bypass authentication as tom.

![alt text](../Browser-and-Session/screenshots//image.png)

4. What You Tried That Failed
    Base64-encoding plain tom (dG9t) without reversing it or keeping the static prefix/suffix failed because the server validates the full token format.

5. Impact
   
    An attacker with one valid account can reverse-engineer the cookie pattern and forge cookies to hijack any user or administrator account (Account Takeover) without knowing their password.

6. Prevention

    Never store predictable user data or rely on Base64 encoding for authentication; instead, generate long, cryptographically random session tokens validated on the server side with HttpOnly and Secure flags.
