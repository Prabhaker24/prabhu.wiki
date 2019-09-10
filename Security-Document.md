# Security Controls Map
This is a diagram which depicts how security works in pravega. (need more help for this) 
# Authentication
This section describes the various default settings and configuration options for how users or processes authenticate to the product subsystems.
## Login Security Settings 
Login security including the topics of login banners, usually presenting legal disclaimers and other usage and privacy policies, failed login behaviour, and account lockout options. (need more help for this)
### 1)Logon Banner configuration
(need to tell about privacy policies)
### 2)Failed Login Behavior
(need to tell about failed login behaviour, no. of failed login steps before the exit behaviour 
is triggered, account lockout steps)
### 3)Emergency user lockout
(users or role which can generate and remove emergency lockout behaviour, description of this behaviour, how tp lock out one or more users etc)
## Authentication Types and Setup
### 1)Configuring local authentication sources
(way of configuring the system to authenticate it using local authentication sources.)
### 2)Configuring Active Directory
(How to configure the system to use LDAP and/or Active Directory (AD) for authentication)
### 3)Certificate/Key Based Authentication
### 4)Multi-factor Authentication
### 5)Other Authentication Sources
### 6)Unauthenticated Interfaces
### 7)Selecting Authentication Sources

## User and Credential Management
### 1)Securing Credentials
### 2)Managing Credentials
### 3)Password Complexity
### 4)Pre-Loaded Accounts
### 5)Default Credentials
### 6)How To Disable Local Accounts

## Authentication to external systems
### 1)Configuring Remote Connections
### 2)Controlling Access to Remote Systems
### 3)Remote Component Authentication
### 4)Credential Security

# Authorization
## General authorization settings 
### 1)Configuring Authorization Rules
### 2)Default Authorizations
### 3)External Authorization Associations
### 4)Entitlement Export
### 5)Actions Not Requiring Authorization

## Role-Based Access Control (RBAC) 
### 1)Default Roles
### 2)Configuring Roles
### 3)Role Mapping
### 4)External Role Associations

# Network security
### 1)Network Exposure
### 2)Communication Security Settings
### 3)Firewall Settings