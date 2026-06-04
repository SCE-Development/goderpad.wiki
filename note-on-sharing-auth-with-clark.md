Yes, this scenario is possible with changes only to App 2, assuming App 1 has been modified to set authentication cookies on a domain shared by both applications.

Here's how it works:

1.  **App 1's Cookie Setup (Completed Change):**
    *   App 1 is now configured to store session information in secure, `HttpOnly` cookies.
    *   Crucially, these cookies must have their `Domain` attribute set to a common parent domain that encompasses both App 1 and App 2 (e.g., if App 1 is `app1.example.com` and App 2 is `app2.example.com`, the cookie domain should be `.example.com`). This allows browsers to send the same cookies to requests for both `app1` and `app2` subdomains.

2.  **App 2's Role (Requires Changes in App 2):**
    *   **Direct Access to App 2:** When a user accesses `app2.example.com` directly, App 2's backend will receive all cookies set for `.example.com`.
    *   **Checking for Valid Session:** App 2's backend needs to implement logic to:
        *   Inspect the received cookies for the specific authentication cookie(s) set by App 1.
        *   Validate these cookies. This might involve:
            *   Decrypting and verifying a signed token within the cookie.
            *   Making a secure *server-to-server* call from App 2's backend to an internal API on App 1's backend to validate the session state associated with the cookie.
    *   **Automatic Login:** If App 2's backend successfully validates the cookie(s), it means the user has a valid session from App 1, and App 2 can treat the user as logged in.

    *   **"Sign In With App 1" Flow:** If App 2's backend finds no valid session cookie:
        1.  **Prompt/Redirect:** App 2's frontend will display a "Sign In With App 1" option. Clicking this (or automatically redirecting if no valid session is found on any page) will direct the user to a dedicated authentication initiation endpoint on App 2 (e.g., `/auth/start`).
        2.  **Redirect to App 1 Login:** App 2's `/auth/start` endpoint will construct a URL for App 1's login page. This URL *must include a `redirect_uri` query parameter* pointing back to a specific callback endpoint on App 2 (e.g., `https://app1.example.com/login?redirect_uri=https://app2.example.com/auth/callback`).
        3.  **User Logs in at App 1:** The user is taken to App 1's login page. Upon successful login, App 1 will:
            *   Set the shared domain authentication cookies.
            *   Redirect the user's browser to the `redirect_uri` provided in the URL (i.e., `https://app2.example.com/auth/callback`). This behavior is standard in most authentication systems and should be supported by App 1's login flow without needing *new* changes beyond its initial cookie setup.
        4.  **App 2's Callback (`/auth/callback`):** When the user's browser hits `https://app2.example.com/auth/callback`, the browser will automatically include the newly set authentication cookies from `.example.com`. App 2's backend at this endpoint will:
            *   Validate the received cookies, just like in the direct access scenario.
            *   If valid, establish the user's session within App 2.
            *   Finally, redirect the user to the intended page within App 2.

This approach ensures that App 2 can leverage App 1's session cookies for automatic login and can gracefully handle unauthenticated users by directing them through App 1's login flow, all without requiring further modifications to App 1's code beyond the initial switch to shared-domain cookies.