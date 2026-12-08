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
============================================================

env:
- name: PASSWORD
  valueFrom:
    secretKeyRef:
      name: app-secret
      key: password


MEMORY:
secretKeyRef -> one secret key


============================================================
IMPORT ALL CONFIGMAP KEYS
============================================================

envFrom:
- configMapRef:
    name: app-config


MEMORY:
envFrom + configMapRef
= all ConfigMap keys


============================================================
IMPORT ALL SECRET KEYS
============================================================

envFrom:
- secretRef:
    name: app-secret


MEMORY:
envFrom + secretRef
= all Secret keys


============================================================
CONFIGMAP AS FILE
============================================================

ConfigMap:

data:
  settings.conf: |
    mode=production

Pod:

volumes:
- name: config-volume
  configMap:
    name: file-config

volumeMounts:
- name: config-volume
  mountPath: /etc/config


Result:

/etc/config/settings.conf

Contains:

mode=production


============================================================
SECRET AS FILE
============================================================

Secret:

stringData:
  password: hunter2

Pod:

volumes:
- name: secret-volume
  secret:
    secretName: file-secret

volumeMounts:
- name: secret-volume
  mountPath: /etc/secret


Result:

/etc/secret/password

Contains:

hunter2


============================================================
VOLUME vs VOLUMEMOUNT
============================================================

Volume
-------
Defines source of data.

Question:
"Where is the data coming from?"

Examples:

configMap:
secret:
emptyDir:
persistentVolumeClaim:


VolumeMount
-----------
Defines location inside container.

Question:
"Where should data appear?"


Example:

volumeMounts:
- name: config-volume
  mountPath: /etc/config


============================================================
EASY ANALOGY
============================================================

Volume
=
USB Drive

VolumeMount
=
Plugging USB Drive into Laptop

mountPath
=
Folder where USB appears


============================================================
COMMON EXAM MISTAKES
============================================================

Correct:

secretKeyRef:
  name: app-secret
  key: password

Wrong:

secretKeyRef:
  name: password
  key: app-secret


Remember:

name = Secret Name

key = Key inside Secret


============================================================
REVISION FORMULA
============================================================

ConfigMap
    |
    +-- env
    |      => one variable
    |
    +-- envFrom
    |      => all variables
    |
    +-- volume
           => files


Secret
    |
    +-- env
    |      => one secret variable
    |
    +-- envFrom
    |      => all secret variables
    |
    +-- volume
           => secret files


Volume
=
Storage Source

VolumeMount
=
Location Inside Container


============================================================
MOST IMPORTANT COMMANDS
============================================================

kubectl get configmap

kubectl get secret

kubectl describe configmap <name>

kubectl describe secret <name>

kubectl exec -it <pod> -- sh

kubectl exec <pod> -- env

kubectl exec <pod> -- cat /path/to/file

kubectl describe pod <pod>

kubectl get pod -o yaml

============================================================
