Using 
* ASP.NET Core 8
* .NET 8
* Duende.IdentityServer 7.0

Integrating user authentication in our client application

Securely accessing APIs from those client applications

Integrating an identity provide with a user database and other identity providers

Getting ready for production and deploying the identity provider

Pre-requisites and Tooling, to better understand we need to know

Good knowledge of c# 12 and some of building asp.net core web applications or web APIs.

Tooling

Jetbrain's Rider or Visual Studio 2022, or Visual Studio Code (Mac/Linux)

When installing make sure you have the ASP.NET and web development selected.
Download the .NET for windows / Mac (.NET SDK)
dotnet.microsoft.com/en-us/download

Application Architectures and Security

API not longer lives in the same domain, server app talks API but talks to google API for maps integration, and those change because we build client side web apps, mobile apps that communicate with apis and apis that communicate apis, so we cannot longer protect, mobile or js apps run at client level, if they need to talk to the api that api needs to be public. 

User credentials should be handled by another component a CENTRAL IDENTITY PROVIDER handles common identity related tasks. 
The other way is finding a way to ensure that the tokens are safe enough for both authentication and authorisation, a protocol that's safe for both.

Finding the CENTRAL IDENTITY PROVIDER 
Working toward a central identity provider. it's the responability of an identity provider to authetnica the user and if needed safely provide proof of identity to an application. Also will let uses manage their accounts. Why do we use them ? 

user registration and management 
locking users out
password policies strength and retes

.. tedious prone to change

Handel them in a central location and reuse them across applications.

Passwords: to safely store password we need to use key stretching algorithms to discourage decrypting the password for the time it takes.
And some other systems might require certificates, other system might require a second or third factor of authentication.

User are accounts are re-used across applications, identity and access management related tasks are common concerns, safely storing account related info is prone to change, means of authentication are added or changed.

Users will use the identity provider to prove who they say they are.

but our Client apps require proof of identity, who the use is, and often need some from of authoriZation to access the api on behalf of the User, or to access 3rd party APIS.

Intro to OAuth2

is an open protocol to allow secure authorization in a simple and standard method from web, mobile and desktop applications.

we can learn is all about authorization, we can authorize a client application to access an API. oaUTH 2 Ddefines an access token and the client application can request such access token and pass it to the api to gain access to that api

Not all apps are created equal, server side apps have different means to store secrets, or an angular app which runs on the client and cannot be trusted by default. So OAuth2 defines how an application can securely get such a token from a security token service or in other words how a client application can achieve authorization. 

Auth Providers are also called services, like Identity Server like Duende.IdentityServer and Azure AD (Microsoft Entra ID), IMPLEMENT THE OAUTH2 STANDARD.

Intro to OpendID Connect 

Is a simple identity layer on top of the OAuth2 protocol. An application can request an identity token next to an access token if needs one, this **identity token** is used to sign to a client application while the same application uses the **access token** to access an api like.

_**Summary**_

_**Identity and Access Management (IAM) belongs to a central location, a central identity provider (IDP) is part of such an IAM SYSTEM.**_
_**The IDP must implement protocols that safely allow authentication and authorization: OpenID Connect and OAuth2.**_
 










