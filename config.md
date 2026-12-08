# Kubernetes Notes - ConfigMaps, Secrets, Volumes

============================================================
CONFIGMAP
============================================================

Purpose:
- Store non-sensitive configuration.
- Key-value pairs.

Examples:
- APP_COLOR=blue
- REGION=us-east
- LOG_LEVEL=debug

Example:

apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config

data:
  APP_COLOR: blue


============================================================
SECRET
============================================================

Purpose:
- Store sensitive information.
- Passwords
- API Keys
- Tokens

Preferred:

stringData:
  password: hunter2

Alternative:

data:
  password: aHVudGVyMg==

Note:
- stringData = plain text
- data = base64 encoded
- Kubernetes converts stringData -> data automatically


============================================================
IMPORTANT
============================================================

Base64 != Encryption

Base64 is encoding only.

Example:

hunter2

Base64:

aHVudGVyMg==

Anyone can decode:

echo aHVudGVyMg== | base64 -d

Result:

hunter2

Security comes from:
- RBAC
- Kubernetes access control
- Secret management
- Encryption at rest


============================================================
SINGLE CONFIGMAP KEY AS ENV VARIABLE
============================================================

env:
- name: APP_COLOR
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: APP_COLOR


MEMORY:
configMapKeyRef -> one key


============================================================
SINGLE SECRET KEY AS ENV VARIABLE
=================================================
