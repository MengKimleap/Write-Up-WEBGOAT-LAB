Login CSRF attack

1. Root Cause

The root cause is that the login process does not properly protect against CSRF attacks. An attacker can force a victim's browser to log in to the attacker's account instead of the victim's own account.

2. Evidence

using my username with the csrf- prefix. I then logged in using the new account in another browser tab

![alt text](../Browser-and-Session/screenshots/Login-CSRF.png)


 and returned to the original tab to click the provided button.

![alt text](../Browser-and-Session/screenshots/Login-CSRF1.png)

What I Tried That Failed

Initially, I needed to create a separate account with the required csrf- prefix. Using my original account did not follow the lab's required procedure. After creating and logging in with the new account, I successfully completed the exercise.

Impact : An attacker could force a victim to log in to the attacker's account. The attacker may then access information or activities that the victim performs within that account.

Prevention : Developers should implement CSRF tokens and validate login requests to ensure they are legitimate. They should also use appropriate Origin validation to prevent unauthorized login requests.