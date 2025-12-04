# Entra–Okta Federation Lab

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?logo=microsoftazure&logoColor=white)
![Azure AD](https://img.shields.io/badge/Azure%20AD-0078D4?logo=microsoft&logoColor=white)
![Okta](https://img.shields.io/badge/Okta-007DC1?logo=okta&logoColor=white)

---

## 🎥 Demo Video (Watch Online)

You can watch the full authentication flow walkthrough here:

➡️ **[Watch the Entra–Okta Federation Demo](https://drive.google.com/file/d/17gbuT1lgp1bEgJx6FCS_MepnemAq2nE2/view?usp=sharing)**

*(Hosted on Google Drive for high-quality streaming)*

---

## 📥 Downloadable Version (Optional)

If you want the original 88 MB screen recording, you can download it here:

➡️ **[Download entra-okta-demo.mov](./entra-okta-demo.mov)**

---

# Federated Authentication Lab: Microsoft Entra ID and Okta

This lab demonstrates a complete authentication flow where Microsoft Entra ID acts as the identity provider and Okta acts as the service provider. The goal is to show how modern identity platforms coordinate directory services, single sign on, federation, roles, and multi factor authentication.

---

## Overview of What the Lab Covers

### 1. Directory Services in Microsoft Entra ID
Users and groups were created in Entra ID to serve as the primary identities in the federation flow. These objects represent the directory layer and provide the source of truth for authentication.

### 2. Entra App Registration for OIDC
An application was registered in Entra ID to generate:
- Client ID  
- Client secret  
- Redirect URI  

These values define how Okta communicates with Entra ID using the OpenID Connect authorization code flow.

### 3. Entra Configured as an External Identity Provider in Okta
Using the values from the App Registration, Entra ID was added to Okta as an external Identity Provider. This enables Okta to redirect incoming authentication requests to Entra ID and receive the resulting authorization response.

### 4. Okta MFA Policy
An authentication policy was applied to the target application in Okta.  
The policy requires at least one strong factor such as Okta Verify.

### 5. End-to-End Sign-In Flow

1. Browser requests authentication from Okta  
2. Okta redirects to the configured Entra ID Identity Provider  
3. User signs in with an Entra ID account  
4. Entra ID returns an authorization code to Okta  
5. Okta handles the code and completes the visible portion of the flow  

---

## How to Reproduce

### Prerequisites
- Okta Developer account  
- Microsoft Entra ID tenant  
- Basic familiarity with OIDC flows  

### Steps
1. Create users and groups in Entra ID  
2. Register an OIDC application in Entra ID  
3. Record the Client ID, Client secret, and Redirect URI  
4. Add Entra ID as an external Identity Provider in Okta  
5. Create an Okta authentication policy and require MFA  
6. Initiate the sign in flow using an authorization URL  
7. Authenticate with an Entra ID account and observe the redirect behavior  

---

## Authorization URL Example

Replace values with your environment:

```
https://yourdomain.okta.com/oauth2/v1/authorize?client_id=YOUR_CLIENT_ID&response_type=code&response_mode=query&scope=openid%20email%20profile&redirect_uri=YOUR_REDIRECT_URI&idp=YOUR_IDP_ID&state=example123&nonce=example456
```

---

## Included Assets
- Google Drive streaming version of the demo video  
- Optional `.mov` downloadable version  
- This README with architecture and configuration details

---

## Purpose
This lab is intended as a concise and practical demonstration of federation between identity platforms and the policy controls that operate around that trust relationship.
