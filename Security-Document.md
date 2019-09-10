# Security Controls Map
This is a diagram which depicts how security works in pravega. (need more help for this) 
# Authentication
This section describes the various default settings and configuration options for how users or processes authenticate to the product subsystems.
Pravega supports pluggable authentication and authorization, The custom implementation performs the implementation of the AuthHandler interface, Administrators and users are allowed to implement their own Authorization/Authentication plugins. Multiple plugins of such kind can exist together. The implementation of plugin follows the Java Service Loader approach. The required Jars for the custom implementation needs to be located in the CLASSPATH to enable the access for Pravega Controller for implementation.
## Login Security Settings 
Login security including the topics of login banners, usually presenting legal disclaimers and other usage and privacy policies, failed login behaviour, and account lockout options. (need more help for this)
### 1)Logon Banner configuration
(need to tell about privacy policies)
### 2)Failed Login Behavior
(need to tell about failed login behaviour, no. of failed login steps before the exit behaviour 
is triggered, account lockout steps)
### 3)Emergency user lockout
(users or role which can generate and remove emergency lockout behaviour, description of this behaviour, how to lock out one or more users etc)
## Authentication Types and Setup
### 1)Configuring local authentication sources
(way of configuring the system to authenticate it using local authentication sources.)
### 2)Configuring Active Directory
(How to configure the system to use LDAP and/or Active Directory (AD) for authentication)
### 3)Certificate/Key Based Authentication
(options to configure using personal digital certificates, SSh authorized key, client or server authentication using tls)
### 4)Multi-factor Authentication
(Integration with RSA Authentication Manager / SecurID or another token-based authentication system)
### 5)Other Authentication Sources
(Describe any other authentication mechanism’s configuration options, such as for Single Sign On (SSO) configurations)
### 6)Unauthenticated Interfaces
(Describe any interfaces within the product which not require authentication to access (such as online help))
### 7)Selecting Authentication Sources
(Description of the behaviour for selection among different authentication sources (if multiple sources can be configured))

## User and Credential Management
### 1)Pre-Loaded Accounts
(Describe default/pre-loaded accounts and their purpose within the product or subsystem)
### 2)Default Credentials
(Describe default/pre-loaded credentials)
### 3)How To Disable Local Accounts	
(Describe how to disable or remove local accounts.)
### 4)Managing Credentials
(Describe options for managing credentials within the product.)
### 5)Securing Credentials
(Describe settings for security local credentials)
### 6)Password Complexity
(Describe customer options for creating password complexity and strength rules, including any limitations.)

## Authentication to external systems
### 1)Configuring Remote Connections
(How to configure a connection or integration to an external system)
### 2)Controlling Access to Remote Systems
(Access control options for external systems accessing the product or subsystem)
### 3)Remote Component Authentication
(How to provide credentials to use to authenticate to the external system)
### 4)Credential Security
(Options for securing credentials used to connect to remote systems)

# Authorization
## General authorization settings 
### 1)Configuring Authorization Rules
(Describe how to configure authorization for users or processes)
### 2)Default Authorizations
(Default account privilege assignments)
### 3)External Authorization Associations
(How to connect authorization to LDAP or AD-based subjects)
### 4)Entitlement Export
(Describe how a user would generate a report of authorizations)
### 5)Actions Not Requiring Authorization
(Describe actions which may be allowed without explicit authorization

## Role-Based Access Control (RBAC) 
## Setting up RBAC for Pravega operator

### Use non-default service accounts

You can optionally configure non-default service accounts for the Bookkeeper, Pravega Controller, and Pravega Segment Store pods.

For BookKeeper, set the `serviceAccountName` field under the `bookkeeper` block.

```
...
spec:
  bookkeeper:
    serviceAccountName: bk-service-account
...
```

For Pravega, set the `controllerServiceAccountName` and `segmentStoreServiceAccountName` fields under the `pravega` block.

```
...
spec:
  pravega:
    controllerServiceAccountName: ctrl-service-account
    segmentStoreServiceAccountName: ss-service-account
...
```

If external access is enabled in your Pravega cluster, Segment Store pods will require access to some Kubernetes API endpoints to obtain the external IP and port. Make sure that the service account you are using for the Segment Store has, at least, the following permissions.

```
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: pravega-components
  namespace: "pravega-namespace"
rules:
- apiGroups: ["pravega.pravega.io"]
  resources: ["*"]
  verbs: ["get"]
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get"]
---
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: pravega-components
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get"]
```

Replace the `namespace` with your own namespace.

### Installing on a Custom Namespace with RBAC enabled

Create the namespace.

```
$ kubectl create namespace pravega-io
```

Update the namespace configured in the `deploy/role_binding.yaml` file.

```
$ sed -i -e 's/namespace: default/namespace: pravega-io/g' deploy/role_binding.yaml
```

Apply the changes.

```
$ kubectl -n pravega-io apply -f deploy
```

Note that the Pravega operator only monitors the `PravegaCluster` resources which are created in the same namespace, `pravega-io` in this example. Therefore, before creating a `PravegaCluster` resource, make sure an operator exists in that namespace.

```
$ kubectl -n pravega-io create -f example/cr.yaml
```

```
$ kubectl -n pravega-io get pravegaclusters
NAME      AGE
pravega   28m
```

```
$ kubectl -n pravega-io get pods -l pravega_cluster=pravega
NAME                                          READY     STATUS    RESTARTS   AGE
pravega-bookie-0                              1/1       Running   0          29m
pravega-bookie-1                              1/1       Running   0          29m
pravega-bookie-2                              1/1       Running   0          29m
pravega-pravega-controller-6c54fdcdf5-947nw   1/1       Running   0          29m
pravega-pravega-segmentstore-0                1/1       Running   0          29m
pravega-pravega-segmentstore-1                1/1       Running   0          29m
pravega-pravega-segmentstore-2                1/1       Running   0          29m
```
# Network security
### 1)Network Exposure
### 2)Communication Security Settings
### 3)Firewall Settings