# Microsoft 365 & Salesforce: Application Deployment, SSO, and RBAC

## 📌 Project Overview

This project demonstrates the deployment and identity integration of Microsoft 365 and Salesforce for a fictional organization, **Mocorperate**.

It covers centralized identity, single sign-on (SSO) with SAML federation, role-based access control (RBAC), and least-privilege access across business applications. The goal was to simulate how an organization integrates SaaS applications into an enterprise Identity and Access Management (IAM) environment.

## 🎯 Objectives

- Deploy and configure Microsoft 365
- Configure Salesforce as a business application
- Configure user identities and application access
- Implement SAML 2.0 single sign-on from Okta to Salesforce
- Configure Salesforce RBAC with roles, profiles, and permission sets
- Create role-based access for HR users
- Apply least-privilege principles
- Test authentication and authorization
- Troubleshoot identity-mapping and SSO issues
- Document the implementation and security controls

## 🏗️ Environment

| Component | Purpose |
|---|---|
| Microsoft Entra ID | Source of user identities |
| Microsoft 365 | Business productivity applications and licensing |
| Okta | Identity provider (IdP) for Salesforce SSO |
| Salesforce (Developer Edition) | CRM / business application (service provider) |
| SAML 2.0 | Federated authentication |
| Salesforce roles | Record-level visibility through the hierarchy |
| Salesforce profiles | Baseline permissions |
| Salesforce permission sets | Additional permissions |

## 🔐 IAM Architecture

<img width="442" height="394" alt="IAM architecture diagram" src="https://github.com/user-attachments/assets/fef01be4-3521-4c27-b5fc-e65077fda1b2" />

**Identity flow.** Users are created in Microsoft Entra ID, which is the source of identity, and synchronized into Okta. Okta acts as the SAML identity provider for Salesforce. Each Salesforce user is linked to its Okta identity through the Salesforce **Federation ID**.

---

# Part 1: Application Deployment & SSO

## 1. Microsoft 365 Deployment

Microsoft 365 was configured as the organization's productivity platform. The deployment included:

- User account configuration
- Microsoft 365 licensing based on each user's required services
- Application access
- Authentication testing

**Evidence**

<img width="935" height="378" alt="Microsoft 365 user and license configuration" src="https://github.com/user-attachments/assets/3843efa7-c518-4786-a3da-15482c382890" />

<img width="959" height="451" alt="Microsoft 365 license assignment" src="https://github.com/user-attachments/assets/4ca24dfb-6581-43c7-8ddb-d514e6548969" />

<img width="949" height="302" alt="Microsoft 365 user account" src="https://github.com/user-attachments/assets/8f46d7da-4309-4ea2-9b93-79c887eece09" />

## 2. Salesforce Deployment

Salesforce was deployed as the organization's CRM application and configured to support organizational users, SSO, a role hierarchy, profiles, permission sets, and least-privilege access.

**Evidence**

<img width="773" height="393" alt="Salesforce environment" src="https://github.com/user-attachments/assets/ae415e72-3a95-4d9d-81d9-b0c3759b744b" />

## 3. Salesforce SSO Implementation

Salesforce was configured for federated authentication using SAML-based single sign-on, with Okta as the identity provider. I tested the flow by launching Salesforce from the user's Okta dashboard tile (IdP-initiated SSO):

```text
User signs in to Okta
        │
        ▼
Clicks the Salesforce tile
        │
        ▼
Okta generates a signed SAML assertion
(NameID = Okta username)
        │
        ▼
Salesforce validates the assertion
(issuer, certificate, audience / Entity ID)
        │
        ▼
Salesforce matches NameID to the user's Federation ID
        │
        ▼
User is signed in to Salesforce
```

**SAML configuration in Salesforce**

- Identity provider issuer and login URL from Okta
- Okta signing certificate
- Entity ID (must match the audience Okta sends)
- SAML identity type: Federation ID
- Federation ID on each Salesforce user set to that user's Okta username

**SAML configuration in Okta**

- Salesforce app integration assigned to the test user
- Application username format: Okta username

## 4. SSO Validation

The SSO connection was tested with a dedicated test user, not the Salesforce administrator account.

1. The user signed in to Okta.
2. The user opened the Salesforce tile.
3. Okta sent a SAML assertion to Salesforce.
4. Salesforce validated the assertion and mapped the identity to the correct user through the Federation ID.
5. The user was signed in to Salesforce without entering a Salesforce password.

**Result:** ✅ SSO successful

## 5. SSO Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Login ended on the Salesforce **"Single Sign-On Error"** page (SamlError) | The Entity ID in the Salesforce SAML configuration did not match the audience in the assertion Okta was sending | Changed the Entity ID to the `my.salesforce.com` address (without `.develop`) so it matched the audience from Okta |
| Early tests were unreliable and hard to read | I was testing with the same Salesforce administrator account that managed the configuration | Removed the SAML configuration and started over with a separate Standard User test account |
| User not matched after a successful Okta sign-in | The Federation ID has to match the Okta username exactly, and it is case-sensitive | Set the Federation ID to the exact Okta username |

**Lesson learned.** A successful sign-in at the identity provider does not mean the application will accept or map the user. The whole chain has to be validated: issuer, certificate, audience/Entity ID, and the NameID-to-Federation ID mapping.

---

# Part 2: Salesforce Authorization (RBAC)

## 6. Salesforce RBAC Implementation

Authentication determines who the user is. Authorization determines what the user can access. Salesforce authorization was implemented with three controls:

```text
                  Salesforce Authorization
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
           Role         Profile     Permission Set
             │             │             │
             ▼             ▼             ▼
         Record        Baseline      Additional
       Visibility     Permissions    Permissions
```

## 7. Salesforce Role Hierarchy

A Human Resources role hierarchy was created to represent organizational responsibility:

```text
SVP Human Resources
        │
        ▼
   HR Manager
        │
        ▼
   HR Employee
```

The hierarchy gives increasing record visibility based on organizational responsibility.

**Evidence**

<img width="1366" height="603" alt="Salesforce role hierarchy" src="https://github.com/user-attachments/assets/38c51683-e257-4dca-a823-5ac84ce9d9a6" />

<img width="457" height="382" alt="Salesforce role hierarchy detail" src="https://github.com/user-attachments/assets/04a99732-daa0-41ee-8403-2e3a058aa21d" />

## 8. HR Employee Access

| Setting | Value |
|---|---|
| Role | HR Employee |
| Profile | Mocorperate HR Employee |
| Permission set | Mocorperate HR Employee Access |

The HR Employee access model follows least privilege: the user gets what normal HR work requires and no administrative capabilities such as Modify All Data, View All Data, Manage Users, Manage Roles, Manage Profiles and Permission Sets, Customize Application, Author Apex, or Modify Metadata.

**Example object access**

| Salesforce object | Access |
|---|---|
| Accounts | Read |
| Contacts | Read / Create / Edit |
| Cases | Read / Create / Edit |
| Leads | Restricted |
| Opportunities | Restricted |
| Administrative objects | Restricted |

**Evidence**

<img width="1558" height="499" alt="HR Employee profile and permission set" src="https://github.com/user-attachments/assets/2b3ff70d-606b-4d29-8f81-fedd17373587" />

## 9. HR Manager Access

| Setting | Value |
|---|---|
| Role | HR Manager |
| Profile | Mocorperate HR Manager |
| Permission set | Mocorperate HR Manager Access |

The HR Manager receives broader access than an HR Employee because of increased business responsibilities, but does not automatically receive Salesforce administrator privileges.

**Evidence**

<img width="1189" height="522" alt="HR Manager profile" src="https://github.com/user-attachments/assets/254b1706-0144-4a56-8bf0-2c2ab7077cce" />

<img width="1257" height="804" alt="HR Manager permission set" src="https://github.com/user-attachments/assets/e6c65176-9696-4329-b3f7-4ba984db12e6" />

## 10. Access Control Model

| Control | Function |
|---|---|
| Role | Determines record visibility through the hierarchy |
| Profile | Defines baseline permissions |
| Permission set | Adds specific permissions without changing the profile |
| User | Receives the combined access |

Users are not given access simply because they belong to a department. Access is based on job responsibility, organizational role, and the specific Salesforce objects and actions each role needs.

---

# Part 3: Validation & Summary

## 11. Testing & Validation

| Test | Expected result | Status |
|---|---|---|
| Microsoft 365 authentication | User successfully authenticates | ✅ Pass |
| Microsoft 365 license assignment | User receives assigned services | ✅ Pass |
| Salesforce SSO | User authenticates through Okta | ✅ Pass |
| SAML identity mapping | Correct Salesforce user identified through Federation ID | ✅ Pass |
| HR Employee access | Limited business access | ✅ Pass |
| HR Manager access | Broader HR access | ✅ Pass |
| Administrative permissions | Restricted from HR users | ✅ Pass |
| Salesforce role hierarchy | Record access follows the hierarchy | ✅ Pass |

## 12. Security Controls Implemented

- 🔑 **Centralized identity:** Entra ID as the source of identity, with Okta as the IdP for Salesforce
- 🔐 **Single sign-on:** Users reach Salesforce through Okta without a separate Salesforce password
- 🧩 **SAML federation:** Signed assertions validated by issuer, certificate, and audience
- 👥 **Role-based access control:** Salesforce roles, profiles, and permission sets aligned to job responsibility
- 🔒 **Least privilege:** HR users restricted to the permissions their roles require
- 📊 **Access validation:** Authentication and authorization tested after implementation

## 13. Skills Demonstrated

- **IAM:** RBAC · Least privilege · Authentication vs. authorization · Identity federation · SSO · SAML 2.0 · Federation ID · Identity mapping
- **Microsoft:** Microsoft Entra ID · Microsoft 365 · User and license management
- **Okta:** SAML app integration · Application assignment · Username mapping
- **Salesforce:** Roles · Profiles · Permission sets · SAML SSO · User access management
- **Troubleshooting:** SAML errors · Audience/Entity ID mismatch · Identity mapping · Authorization testing

## 📌 Conclusion

This project applies IAM principles to real SaaS applications. Microsoft 365 and Salesforce were deployed as business applications, federated authentication through Okta gave users single sign-on to Salesforce, and Salesforce authorization was kept separate from authentication through roles, profiles, and permission sets.
