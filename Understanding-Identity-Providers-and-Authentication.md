# Understanding Identity Providers and Authentication

Identity providers offer centralized authentication services for multiple applications. These services commonly implement the industry-standard **OpenID Connect** for seamless integration. By the end of this module, you’ll have a comprehensive understanding of identity providers, especially in combination with **BFF (Backend for Frontend)**.

## Why Cookies Alone May Not Suffice

In scenarios where your organization’s application landscape resembles the one below, relying solely on cookie authentication may not be adequate.

### Example Scenario
Imagine two front ends for the same application:
- One is a web application.
- The other is a mobile application.

Both front ends:
- Use separate **BFF implementations** for authentication.
- Communicate with distinct **web APIs** to fetch and manipulate data.

**Challenges:**
1. Users expect to use the same credentials across both front ends.
2. APIs must restrict access and authenticate users independently of front-end cookies because:
   - Cookies are domain-restricted.
   - The applications operate separately.

## The Role of an Identity Provider

To address these challenges, a centralized authentication system via an **identity provider** is introduced.

### What is an Identity Provider?
An identity provider:
- Acts as a centralized authentication service.
- Functions as a specialized API within the application ecosystem.
- Manages the user store and claims, enabling a centralized authentication approach.

**Benefits:**
- Users can manage their accounts, passwords, and two-factor authentication via the identity provider.
- Enables **Single Sign-On (SSO)** across applications.

### Single Sign-On (SSO) in Action
For instance:
- Logging into a Microsoft or Google email app allows seamless access to their calendar app without re-authentication.
- All trusted applications within the organization leverage the same identity provider, ensuring users log in only once.

## How Authentication Works with Identity Providers

1. **Login Process:**
   - The React app redirects to the identity provider for login.
   - The identity provider handles the login process, setting an identity cookie in the browser.

2. **Claims Management:**
   - The identity provider sends user information and claims to the back end.
   - The back end sets its own identity cookie based on these claims.

3. **Subsequent Requests:**
   - Authentication is handled using the identity cookie.
   - The identity provider isn’t required again until the user interacts with another application.

4. **Cross-Application Authentication:**
   - When accessing another app within the organization, the identity provider detects the existing identity cookie and skips the login process.
   - The new application receives user information, sets its own cookie, and the user is seamlessly authenticated.

## Implementing This in Your Application

This module demonstrates how to integrate an identity provider into your application landscape. Key steps include:

1. **Starting Services:**
   - Launch both the back end and the identity provider. Ensure the back end serves the React application via a reverse proxy.

2. **Login Flow:**
   - Upon clicking the **Login** button in the React app, you’re redirected to the identity provider for authentication.
   - After successful login, you’re redirected back to the React app, where the user is greeted with a **Logout** button.

## Example: Landscape Hub Application

The landscape-hub app showcases how to:
- Use a .NET-based identity provider.
- Integrate a React front end with authentication handled by the identity provider.

To run this example:
1. Start the back end and the identity provider projects.
2. Test the login functionality and observe the seamless redirection flow.

