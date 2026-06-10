# 📜 Kubernetes Logging with Elasticsearch, Fluent Bit & Kibana

## 📖 Project Overview

This project demonstrates the implementation of a centralized logging solution on a Kubernetes cluster using:

- Elasticsearch
- Fluent Bit
- Kibana
- Helm

The objective of this project is to build a centralized logging solution for Kubernetes that enables log collection, storage, searching, and visualization through a single dashboard.

---

# 🏗️ Architecture

```text
Application Pods
       │
       ▼
  Fluent Bit
       │
       ▼
 Elasticsearch
       │
       ▼
    Kibana
```

---

# 🚀 Step 1: Add Helm Repositories

Update Helm repositories with the required charts.

```bash
helm repo add elastic https://helm.elastic.co

helm repo add fluent https://fluent.github.io/helm-charts

helm repo update
```

---

# 🗄️ Step 2: Deploy Elasticsearch

Deploy Elasticsearch with optimized resource limits suitable for smaller Kubernetes clusters.

```bash
helm install elasticsearch elastic/elasticsearch \
  --set replicas=1 \
  --set minimumMasterNodes=1 \
  --set persistence.enabled=false \
  --set resources.requests.cpu="200m" \
  --set resources.requests.memory="1Gi" \
  --set resources.limits.cpu="1000m" \
  --set resources.limits.memory="2Gi" \
  --set esJavaOpts="-Xmx1g -Xms1g"
```

⚠️ Wait until Elasticsearch reaches:

```text
1/1 Running
```

Monitor Pods:

```bash
kubectl get pods -w
```

---

# 🔐 Step 3: Retrieve Elasticsearch Credentials

Elasticsearch 8 automatically generates credentials during installation.

Retrieve the password:

```bash
ELASTIC_PASS=$(kubectl get secret elasticsearch-master-credentials -o jsonpath="{.data.password}" | base64 --decode)

echo "Your password is: $ELASTIC_PASS"
```

Save this password as it will be required for Fluent Bit and Kibana authentication.

---

# 🕵️ Step 4: Deploy Fluent Bit

Since Elasticsearch 8 requires authentication and HTTPS communication, create a custom values file.

## Create Values File

```bash
cat <<EOF > fluent-bit-values.yaml
config:
  outputs: |
    [OUTPUT]
        Name es
        Match *
        Host elasticsearch-master
        Port 9200
        HTTP_User elastic
        HTTP_Passwd $ELASTIC_PASS
        tls On
        tls.verify Off
        Suppress_Type_Name On
EOF
```

## Deploy Fluent Bit

```bash
helm install fluent-bit fluent/fluent-bit -f fluent-bit-values.yaml
```

If upgrading:

```bash
helm upgrade fluent-bit fluent/fluent-bit -f fluent-bit-values.yaml
```

Verify Deployment:

```bash
kubectl get pods
```

---

# 📊 Step 5: Deploy Kibana

Deploy Kibana with optimized resource requests and limits.

```bash
helm install kibana elastic/kibana \
  --set resources.requests.cpu="100m" \
  --set resources.requests.memory="500Mi" \
  --set resources.limits.cpu="1000m" \
  --set resources.limits.memory="1Gi"
```

Wait until Kibana reaches:

```text
1/1 Running
```

Verify:

```bash
kubectl get pods
```

---

# 🌐 Step 6: Expose Kibana

Expose Kibana using NodePort.

```bash
kubectl patch svc kibana-kibana -p '{"spec":{"type":"NodePort","ports":[{"port":5601,"nodePort":32021}]}}'
```

Verify:

```bash
kubectl get svc
```

Ensure port **32021** is open in the AWS Security Group.

Access Kibana:

```text
http://<EC2-PUBLIC-IP>:32021
```

## Login Credentials

Username:

```text
elastic
```

Password:

```bash
echo $ELASTIC_PASS
```

---

# 🎯 Step 7: Configure Kibana Data Views

After logging into Kibana:

1. Navigate to **Stack Management**
2. Click **Data Views**
3. Select **Create Data View**

Configuration:

```text
Name: Kubernetes Logs

Index Pattern: fluent-bit-*

Timestamp Field: @timestamp
```

Save the Data View.

Navigate to:

```text
Discover
```

to view Kubernetes logs.

---

# ✅ Verification

Verify that logs are being collected successfully.

Generate a test log:

```bash
kubectl run log-generator \
--image=busybox \
--restart=Never \
-- sh -c "while true; do echo hello-kubernetes; sleep 5; done"
```

Navigate to:

```text
Kibana → Discover
```

Search for:

```text
hello-kubernetes
```

If the logs appear, the logging pipeline is working successfully.

---

# 📸 Screenshots

## Elasticsearch Deployment

<img width="1919" height="742" alt="Elasticsearch Deployment" src="https://github.com/user-attachments/assets/9da290f4-5344-4f18-84b0-97d0dab6b657" />

---

## Elasticsearch Running Pod & Password Retrieval

<img width="867" height="153" alt="Elasticsearch Pod" src="https://github.com/user-attachments/assets/68397746-efe1-4b8c-9bb2-4a175c0d1ef1" />

<img width="1919" height="137" alt="Password Retrieval" src="https://github.com/user-attachments/assets/87971649-4604-4985-bdef-ad64e8f4d258" />

---

## Fluent Bit Deployment

<img width="1918" height="723" alt="Fluent Bit Deployment" src="https://github.com/user-attachments/assets/7d16b757-34a4-4d2e-8615-4c1412a7416e" />

---

## Kibana Deployment

<img width="1919" height="342" alt="Kibana Deployment" src="https://github.com/user-attachments/assets/1ac162fc-db26-4494-b50c-ff29315253b9" />

<img width="855" height="172" alt="Kibana Pod Verification" src="https://github.com/user-attachments/assets/1ac31992-756c-48b5-982f-7d99566ae33c" />

---

## Accessing Kibana

<img width="1919" height="1079" alt="Kibana Login" src="https://github.com/user-attachments/assets/4c361ff3-6211-4c87-96ae-3c67f485a239" />

<img width="1919" height="1079" alt="Kibana Dashboard" src="https://github.com/user-attachments/assets/9dc2af52-bda8-42f2-9b63-1a11f43f59ce" />

---

## Data View Configuration

<img width="1919" height="1079" alt="Create Data View" src="https://github.com/user-attachments/assets/fe236adc-81b5-44f3-a933-bcd54d4db136" />

<img width="1918" height="1079" alt="Data View Configuration" src="https://github.com/user-attachments/assets/9e41e101-284c-43e2-a7ec-75a86d2e707c" />

---

## Viewing Logs

<img width="1919" height="1079" alt="Discover Logs" src="https://github.com/user-attachments/assets/ed621d85-a2fc-4110-9b4d-9f35884fa208" />

---

# 🚨 Troubleshooting & Common Issues

## Issue 1: Kibana Server Is Not Ready Yet

### Error

```text
Kibana server is not ready yet
```

### Cause

Kibana cannot establish communication with Elasticsearch.

### Resolution

Verify Elasticsearch health:

```bash
kubectl get pods -A | grep elastic

kubectl get svc -A | grep elastic

kubectl get endpoints -A | grep elastic
```

Restart Kibana if required:

```bash
kubectl rollout restart deployment kibana-kibana
```

---

## Issue 2: Invalid Username or Password

### Error

```text
Invalid username or password
```

### Resolution

Retrieve Elasticsearch password again:

```bash
kubectl get secret elasticsearch-master-credentials \
-o jsonpath="{.data.password}" | base64 --decode
```

Login using:

```text
Username: elastic
Password: <retrieved-password>
```

---

## Issue 3: Fluent Bit Cannot Connect to Elasticsearch

### Error

```text
[http_client] broken connection
```

### Cause

TLS or Authentication Misconfiguration.

### Resolution

Verify:

```yaml
tls On
tls.verify Off
Suppress_Type_Name On
```

exists in:

```text
fluent-bit-values.yaml
```

Redeploy Fluent Bit:

```bash
helm upgrade fluent-bit fluent/fluent-bit -f fluent-bit-values.yaml
```

---

# 🎯 What I Learned

Through this project, I gained hands-on experience with:

- Centralized Logging Architecture in Kubernetes
- Deploying Elasticsearch using Helm
- Configuring Fluent Bit for Log Collection
- Deploying and Managing Kibana Dashboards
- Kubernetes Secrets Management
- Elasticsearch Authentication & TLS Configuration
- Kubernetes Service Exposure using NodePort
- Log Aggregation and Search
- Troubleshooting Authentication Issues
- Troubleshooting Elasticsearch-Kibana Connectivity
- Production-Style Observability Practices

---
