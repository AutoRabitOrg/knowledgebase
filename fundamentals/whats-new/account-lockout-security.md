# Account Lockout Security

### **Overview**

ARM has enhanced its account lockout mechanism to strengthen protection against unauthorized access and brute-force attacks.

When an account is locked after exceeding the configured number of unsuccessful login attempts, it remains locked until the user successfully completes security code verification or resets their password.

### **Unlocking a Locked Account**

Users can unlock their accounts using either of the following methods.

#### **1. Login Using Security Code**

1. Navigate to the ARM login page.
2. Enter your username and password.
3. Enter the latest valid security code.
4. Complete the authentication process.

Upon successful verification, ARM unlocks the account and resets the failed login attempt counter.

Incorrect, expired, or previously generated security codes are not accepted.

#### **2. Reset Password**

1. Navigate to the ARM login page.
2. Click **Forgot Password**.
3. Follow the existing password reset link workflow.
4. Complete the password reset process.
5. Log in using the updated credentials.

ARM unlocks the account and resets the failed login attempt counter only after the password has been successfully reset.

### **Account Lockout Behavior**

| Scenario                                                      | ARM Behavior                                                       |
| ------------------------------------------------------------- | ------------------------------------------------------------------ |
| Multiple unsuccessful login attempts                          | Account is locked according to the configured security policy.     |
| Opening a new browser tab, window, or session                 | Account remains locked.                                            |
| Refreshing the login page                                     | Account remains locked.                                            |
| Entering correct credentials without a security code          | Authentication is not permitted.                                   |
| Entering valid credentials and the latest valid security code | Account is unlocked and authentication succeeds.                   |
| Entering an incorrect or expired security code                | Account remains locked.                                            |
| Requesting a password reset                                   | Account remains locked until the password is successfully reset.   |
| Successfully resetting the password                           | Account is unlocked and the failed login attempt counter is reset. |

### **Important Considerations**

* Account lockout restrictions remain enforced across browser sessions, page refreshes, and navigation between authentication pages.
* Only the latest valid security code is accepted.
* Requesting or opening a password reset link does not unlock the account.
* Existing failed login attempt thresholds and security code expiration policies remain unchanged.
* Existing authentication and password recovery workflows remain unaffected.

### **Benefits**

* Strengthened protection against unauthorized access.
* Improved protection against brute-force attacks.
* Consistent enforcement of account lockout restrictions.
* Secure account recovery through existing authentication workflows.
