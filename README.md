# Microsoft-365-Salesforce-Application-Deployment-and-SSO-configuration.

## 📌 Project Overview

This project demonstrates the deployment and identity integration of **Microsoft 365 and Salesforce** for a fictional organization, **Mocorperate**.

The project focused on implementing centralized identity, **Single Sign-On (SSO)**, **SAML federation**, **Role-Based Access Control (RBAC)**, and **least-privilege access** across business applications.

The goal was to simulate how an organization can integrate SaaS applications into an enterprise Identity and Access Management (IAM) environment.

---

## 🎯 Project Objectives

- Deploy and configure Microsoft 365
- Configure Salesforce as a business application
- Configure user identities and application access
- Implement Single Sign-On (SSO)
- Configure SAML-based authentication for Salesforce
- Configure Salesforce RBAC
- Create role-based access for HR users
- Implement profiles and permission sets
- Apply least-privilege principles
- Test authentication and authorization
- Troubleshoot identity-mapping and SSO issues
- Document the implementation and security controls

---

# 🏗️ Environment

| Component | Purpose |
|---|---|
| Microsoft Entra ID | Identity and access management |
| Microsoft 365 | Business productivity application |
| Okta | Application integration / identity platform |
| Salesforce | CRM / business application |
| SAML 2.0 | Federated authentication |
| Salesforce Roles | Record-level hierarchy |
| Salesforce Profiles | Baseline authorization |
| Salesforce Permission Sets | Additional permissions |

---

# 🔐 IAM Architecture

```text
                         MOCORPERATE
                              │
                              ▼
                  ┌─────────────────────┐
                  │   Identity Layer    │
                  │                     │
                  │ Microsoft Entra ID  │
                  │       / Okta        │
                  └──────────┬──────────┘
                             │
                  ┌──────────┴──────────┐
                  │                     │
                  ▼                     ▼
        ┌──────────────────┐   ┌──────────────────┐
        │   Microsoft 365  │   │    Salesforce    │
        │                  │   │                  │
        │ User Access      │   │ SAML SSO         │
        │ Authentication   │   │ RBAC             │
        │ Licensing        │   │ Profiles         │
        └──────────────────┘   │ Permission Sets │
                               └──────────────────┘
```

---

# 1. Microsoft 365 Deployment

## Overview

Microsoft 365 was configured as the organization's business productivity platform.

The deployment included:

- User account configuration
- Microsoft 365 licensing
- Identity integration
- Application access
- Authentication testing

Users were assigned the appropriate Microsoft 365 licenses based on their required services.

### Evidence



---

# 2. Salesforce Deployment

Salesforce was deployed as the organization's CRM/business application.

The Salesforce environment was configured to support:

- Organizational users
- Authentication
- SSO
- Role hierarchy
- Profiles
- Permission sets
- Least-privilege access

### Evidence

![Salesforce Organization](screenshots/03-salesforce-org.png)

---

# 3. Salesforce SSO Implementation

## Authentication Architecture

Salesforce was configured for federated authentication using **SAML-based Single Sign-On**.

The authentication flow was:

```text
User
 │
 ▼
Salesforce
 │
 │ SAML Authentication Request
 ▼
Identity Provider
 │
 │ User Authentication
 ▼
Identity Provider
 │
 │ SAML Assertion
 ▼
Salesforce
 │
 ▼
Authenticated User
```

This allows users to authenticate through the organization's identity platform rather than relying solely on separate Salesforce authentication.

---

## SAML Configuration

The Salesforce SSO configuration included:

- Identity Provider configuration
- Service Provider configuration
- SSO URL
- Entity ID
- SAML certificate
- User identity mapping
- Federation ID
- SAML assertion validation

### Evidence

![Salesforce SAML Configuration](screenshots/04-salesforce-saml-config.png)

---

# 4. SSO Validation

The configured SSO connection was tested using an organizational user.

### Test Process

1. User accessed Salesforce.
2. Salesforce initiated the configured SSO process.
3. User was redirected to the Identity Provider.
4. Identity Provider authenticated the user.
5. A SAML assertion was generated.
6. Salesforce received the assertion.
7. Salesforce mapped the identity to the correct user.
8. User successfully accessed Salesforce.

### Result

**SSO Status: ✅ Successful**

### Evidence

![Salesforce SSO Success](screenshots/05-salesforce-sso-success.png)

---

# 5. Salesforce RBAC Implementation

Authentication determines **who the user is**.

Authorization determines **what the user can access**.

Salesforce authorization was implemented using three primary controls:

```text
                  Salesforce Authorization
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
           Role         Profile     Permission Set
             │             │             │
             ▼             ▼             ▼
        Record          Baseline       Additional
        Visibility      Permissions    Permissions
```

---

# 6. Salesforce Role Hierarchy

A Human Resources role hierarchy was created to represent organizational responsibility.

```text
SVP Human Resources
        │
        ▼
   HR Manager
        │
        ▼
   HR Employee
```

The hierarchy provides increasing record visibility based on organizational responsibility.

### Evidence

![Salesforce Role Hierarchy](screenshots/06-salesforce-role-hierarchy.png)

---

# 7. HR Employee Access

## Role

`HR Employee`

## Profile

`Mocorperate HR Employee`

## Permission Set

`Mocorperate HR Employee Access`

The HR Employee access model was designed around the **principle of least privilege**.

The user receives the permissions required for normal HR activities without unnecessary administrative privileges.

### Restricted Administrative Permissions

The HR Employee profile does not provide high-level administrative capabilities such as:

- Modify All Data
- View All Data
- Manage Users
- Manage Roles
- Manage Profiles and Permission Sets
- Customize Application
- Author Apex
- Modify Metadata

### Example Object Access

| Salesforce Object | Access |
|---|---|
| Accounts | Read |
| Contacts | Read / Create / Edit |
| Cases | Read / Create / Edit |
| Leads | Restricted |
| Opportunities | Restricted |
| Administrative Objects | Restricted |

### Evidence

![HR Employee Profile](screenshots/07-hr-employee-profile.png)

![HR Employee Permission Set](screenshots/08-hr-employee-permission-set.png)

---

# 8. HR Manager Access

## Role

`HR Manager`

## Profile

`Mocorperate HR Manager`

## Permission Set

`Mocorperate HR Manager Access`

The HR Manager receives broader access than an HR Employee because of increased business responsibilities.

However, the manager does not automatically receive Salesforce Administrator-level privileges.

This demonstrates **least privilege based on job responsibility**.

```text
HR Employee
     │
     │ Limited HR access
     ▼
HR Manager
     │
     │ Increased HR access
     ▼
SVP Human Resources
```

### Evidence

![HR Manager Profile](screenshots/09-hr-manager-profile.png)

![HR Manager Permission Set](screenshots/10-hr-manager-permission-set.png)

---

# 9. Access Control Model

The final Salesforce authorization model separates the different IAM controls.

| Control | Function |
|---|---|
| Role | Determines record visibility through hierarchy |
| Profile | Defines baseline permissions |
| Permission Set | Adds specific permissions |
| User | Receives the assigned access |

### Important IAM Principle

A Salesforce **Role does not replace a Profile**.

A user can have:

```text
User
 ├── Role
 ├── Profile
 └── Permission Set(s)
```

Each component serves a different authorization purpose.

---

# 10. Authentication vs Authorization

This project demonstrates the distinction between authentication and authorization.

### Authentication

**Question: Who are you?**

Implemented through:

- Identity Provider
- SSO
- SAML
- Federation
- Identity mapping

### Authorization

**Question: What are you allowed to do?**

Implemented through:

- Salesforce Roles
- Salesforce Profiles
- Permission Sets
- Least-privilege controls

```text
              Authentication
                    │
                    ▼
             "Who are you?"
                    │
                    ▼
                SSO / SAML
                    │
                    ▼
              Authorization
                    │
                    ▼
            "What can you do?"
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
        Role     Profile   Permission
                              Set
```

---

# 11. Least Privilege

The Salesforce implementation follows the principle of least privilege.

Users are not given unrestricted access simply because they belong to a department.

Instead, access is based on:

- Job responsibility
- Organizational role
- Required business functions
- Required Salesforce objects
- Required actions

### Example

```text
HR Employee
   ↓
Limited HR access

HR Manager
   ↓
Broader HR access

Salesforce Administrator
   ↓
Administrative access
```

This prevents normal business users from receiving unnecessary administrative privileges.

---

# 12. Testing & Validation

The environment was tested to validate both authentication and authorization.

| Test | Expected Result | Status |
|---|---|---|
| Microsoft 365 authentication | User successfully authenticates | ✅ PASS |
| Microsoft 365 license assignment | User receives assigned services | ✅ PASS |
| Salesforce SSO | User authenticates through IdP | ✅ PASS |
| SAML identity mapping | Correct Salesforce user identified | ✅ PASS |
| HR Employee access | Limited business access | ✅ PASS |
| HR Manager access | Broader HR access | ✅ PASS |
| Administrative permissions | Restricted from HR users | ✅ PASS |
| Salesforce role hierarchy | Record access follows hierarchy | ✅ PASS |

### Evidence

![Access Testing](screenshots/11-access-testing.png)

---

# 13. SSO Troubleshooting

During the Salesforce SSO implementation, authentication and identity mapping were validated to ensure the Identity Provider and Salesforce were correctly identifying the same user.

Troubleshooting included validation of:

- SAML configuration
- Federation ID
- User identity
- Salesforce user mapping
- Identity Provider configuration
- SSO settings
- Authentication results

The troubleshooting process demonstrated an important IAM principle:

> Successful authentication at the Identity Provider does not always mean the application will successfully authorize or map the user.

The complete authentication chain must be validated.

---

# 14. Security Controls Implemented

### 🔑 Centralized Identity

Applications were integrated with centralized identity infrastructure.

### 🔐 Single Sign-On

Users can authenticate to Salesforce through the configured identity provider.

### 🧩 SAML Federation

SAML was used to exchange authentication information between the Identity Provider and Salesforce.

### 👥 Role-Based Access Control

Salesforce roles were used to organize access according to organizational responsibility.

### 🔒 Least Privilege

Users were restricted to the permissions required for their responsibilities.

### 🛡️ Permission Management

Permission Sets were used to provide additional permissions without unnecessarily modifying baseline profiles.

### 📊 Access Validation

User access was tested after implementation to verify that the authorization model behaved as expected.

---

# 15. Project Results

The project successfully demonstrated the integration of business applications into an IAM environment.

### Implemented

- [x] Microsoft 365 deployment
- [x] Microsoft 365 licensing
- [x] Salesforce deployment
- [x] Salesforce SSO
- [x] SAML federation
- [x] User identity mapping
- [x] Salesforce role hierarchy
- [x] Salesforce profiles
- [x] Salesforce permission sets
- [x] Least-privilege access
- [x] Authentication testing
- [x] Authorization testing
- [x] SSO troubleshooting

---

# 16. IAM Concepts Demonstrated

This project demonstrates practical experience with:

- Identity and Access Management (IAM)
- Authentication
- Authorization
- Single Sign-On (SSO)
- SAML 2.0
- Federated Identity
- Role-Based Access Control (RBAC)
- Least Privilege
- Access Provisioning
- Permission Management
- SaaS Application Integration
- Identity Troubleshooting
- Access Validation

---

# 17. Skills Demonstrated

### Identity & Access Management

- IAM
- RBAC
- Least Privilege
- Authentication
- Authorization
- Access Control

### Identity Federation

- SSO
- SAML
- Federation ID
- Identity Mapping

### Microsoft

- Microsoft Entra ID
- Microsoft 365
- User and License Management

### Salesforce

- Roles
- Profiles
- Permission Sets
- SAML SSO
- User Access Management

### Troubleshooting

- SSO troubleshooting
- Identity mapping
- Authentication validation
- Authorization testing

---

# 18. Repository Structure

```text
mocorperate-iam-app-deployment/
│
├── README.md
│
├── screenshots/
│   ├── 01-m365-tenant.png
│   ├── 02-m365-license.png
│   ├── 03-salesforce-org.png
│   ├── 04-salesforce-saml-config.png
│   ├── 05-salesforce-sso-success.png
│   ├── 06-salesforce-role-hierarchy.png
│   ├── 07-hr-employee-profile.png
│   ├── 08-hr-employee-permission-set.png
│   ├── 09-hr-manager-profile.png
│   ├── 10-hr-manager-permission-set.png
│   └── 11-access-testing.png
│
└── docs/
    └── architecture.md
```

---

# 19. Security & Privacy Notice

This project was created in a controlled lab environment using fictional organizational data.

Screenshots and documentation should not contain:

- Passwords
- API keys
- Client secrets
- Private certificates
- Recovery codes
- Personal information
- Production credentials
- Sensitive tenant information

All sensitive information should be redacted before publishing the repository.

---

# 20. Final Architecture

```text
                         MOCORPERATE
                              │
                              ▼
                 ┌────────────────────────┐
                 │    Identity Layer      │
                 │                        │
                 │ Microsoft Entra ID     │
                 │        / Okta          │
                 └───────────┬────────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
                ▼                         ▼
       ┌─────────────────┐       ┌──────────────────┐
       │  Microsoft 365  │       │    Salesforce    │
       │                 │       │                  │
       │ Authentication  │       │ SAML SSO         │
       │ Licensing       │       │ Role Hierarchy   │
       │ User Access     │       │ Profiles         │
       └─────────────────┘       │ Permission Sets │
                                 │ Least Privilege  │
                                 └──────────────────┘
```

---

# 📌 Conclusion

This project demonstrates how IAM principles can be applied to real-world SaaS applications.

Microsoft 365 and Salesforce were deployed as business applications, while centralized identity and federated authentication were used to improve the authentication experience.

Salesforce authorization was then separated from authentication through the implementation of:

**Roles → Profiles → Permission Sets**

The project demonstrates practical experience with:

**SSO + SAML + RBAC + Least Privilege + SaaS Application Integration**

The resulting environment provides a practical example of how an organization can control **who can access an application, how they authenticate, and what they are allowed to do once inside the application.**

---

## 🚀 Portfolio Highlights

**Application Deployment:** Microsoft 365 & Salesforce

**Identity:** Microsoft Entra ID / Okta

**Authentication:** SSO / SAML

**Authorization:** Salesforce RBAC

**Access Controls:** Roles, Profiles, Permission Sets

**Security Principle:** Least Privilege

**Testing:** Authentication & Authorization Validation
