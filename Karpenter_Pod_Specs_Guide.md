# Karpenter Pod Specs and Provisioner Configuration

## Overview

Karpenter is an open-source autoscaler for Kubernetes that automatically provisions the right compute resources based on workload requirements. Unlike Cluster Autoscaler, Karpenter groups pods by resource requirements and provisions optimal node types.

---

## Table of Contents

1. [Karpenter Architecture](#architecture)
2. [NodePool Configuration](#nodepool)
3. [Pod Spec Examples](#pod-specs)
4. [Disruption Budgets](#disruption)
5. [Resource Templates](#templates)
6. [Best Practices](#best-practices)

---

## <a name="architecture"></a>Karpenter Architecture

```
Workload (Pods)
    ↓
Karpenter Controller
├─ Provisioning (creates nodes)
├─ Consolidation (removes unused nodes)
├─ Disruption (gracefully terminates)
└─ Scheduling (bin-packing)
    ↓
Cloud Provider (AWS, GCP, Azure)
    ├─ EC2 (AWS) / GCE (GCP) / VMs (Azure)
    ├─ Spot Instances (cost optimization)
    └─ On-Demand Instances (reliability)
    ↓
Kubernetes Cluster
    └─ Nodes with optimized instance types
```

**Key Concepts**:
- **NodePool**: Defines node configuration (instance types, zones, security groups)
- **Pod Templates**: Karpenter groups pods by resource requirements
- **Consolidation**: Automatically removes underutilized nodes
- **Disruption**: Gracefully handles node terminations (Spot interruptions, scheduling)
- **Bin-packing**: Efficiently schedules pods across available capacity

---

## <a name="nodepool"></a>NodePool Configuration

### Basic NodePool (Karpenter v0.33+)

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: default
spec:
  # Template defines node configuration
  template:
    metadata:
      labels:
        workload-type: general
        managed-by: karpenter

    spec:
      # Karpenter will provision from this list
      requirements:
        # Instance type families (CPU architecture)
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand", "spot"]
        
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        
        # Instance sizes (t3, t3a, t4g, m5, m6i, c5, etc.)
        - key: node.kubernetes.io/instance-type
          operator: In
          values: [
            "t3.medium", "t3.large", "t3.xlarge",
            "t3a.medium", "t3a.large",
            "m5.large", "m5.xlarge",
            "c5.large", "c5.xlarge"
          ]
        
        # Generation (prefer newer, cost-effective instances)
        - key: karpenter.sh/instance-generation
          operator: Gt
          values: ["5"]
        
        # CPU ranges
        - key: karpenter.sh/cpu
          operator: In
          values: ["1", "2", "4", "8"]
        
        # Memory ranges
        - key: karpenter.sh/memory
          operator: In
          values: ["1024", "2048", "4096", "8192"]

      # Node class (AWS-specific)
      nodeClassRef:
        name: default

      # Kubelet configuration (optional)
      kubelet:
        maxPods: 110
        systemReserved:
          cpu: 100m
          memory: 100Mi
          ephemeralStorage: 1Gi
        kubeReserved:
          cpu: 50m
          memory: 50Mi
        podsPerCore: 2

  # Limits for this NodePool
  limits:
    resources:
      cpu: 1000
      memory: 1000Gi

  # Node disruption budget
  disruption:
    # Consolidation removes underutilized nodes
    consolidateAfter: 30s
    
    # Expire nodes after 604800 seconds (7 days)
    expireAfter: 604800s
    
    # Budget for node disruptions
    budgets:
    - nodes: "10%"  # Can consolidate 10% of nodes
      duration: 5m
      schedule: "0 9 * * mon-fri"
      timezone: "America/New_York"

    - nodes: "0"  # No disruption during business hours
      duration: 8h
      schedule: "9 17 * * mon-fri"
      timezone: "America/New_York"

    # Don't disrupt pods with local storage
    expireAfterDuration: 168h

  # Weight for prioritization (higher = preferred)
  weight: 100

---
# AWS-specific node class
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: default

spec:
  # AMI selection
  amiFamily: AL2
  role: "KarpenterNodeRole-${CLUSTER_NAME}"

  # Subnet selection (VPC configuration)
  subnetSelector:
    karpenter.sh/discovery: "true"
    # OR specify by tags
    # AWS tag: karpenter.sh/discovery=true

  # Security group selection
  securityGroupSelector:
    karpenter.sh/discovery: "true"

  # EC2 instance configuration
  tags:
    Environment: production
    ManagedBy: karpenter
    Service: api

  metadataOptions:
    httpEndpoint: enabled
    httpProtocolIPv6: disabled
    httpPutResponseHopLimit: 2

  # Block device mappings (storage)
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 100Gi
        volumeType: gp3
        deleteOnTermination: true
        encrypted: true

  # User data (optional startup script)
  userData: |
    #!/bin/bash
    echo "Custom startup script"
    # Update system packages
    yum update -y

  # Instance profile name
  iamInstanceProfile: "KarpenterNodeInstanceProfile-${CLUSTER_NAME}"

  # Monitoring
  detailedMonitoring: true

  # Capacity type defaults (can be overridden by NodePool)
  capacityType: on-demand

  # Kubelet system configuration
  kubelet:
    maxPods: 110
    systemReserved:
      cpu: 100m
      memory: 100Mi
      ephemeralStorage: 1Gi
```

---

### High-Performance NodePool (for ML/Compute workloads)

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: compute-optimized
spec:
  template:
    metadata:
      labels:
        workload-type: compute
        gpu: "false"

    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]  # No Spot for critical workloads
        
        - key: node.kubernetes.io/instance-type
          operator: In
          values: [
            "c6i.2xlarge",
            "c6i.4xlarge",
            "c7i.2xlarge",
            "c7i.4xlarge",
            "m6i.2xlarge",
            "m6i.4xlarge"
          ]
        
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        
        - key: karpenter.sh/instance-generation
          operator: Gte
          values: ["6"]

      nodeClassRef:
        name: compute-optimized

  limits:
    resources:
      cpu: 500
      memory: 500Gi

  disruption:
    consolidateAfter: 1m
    expireAfter: 720h
    budgets:
    - nodes: "0"  # No consolidation (prevent service disruption)

  weight: 50

---
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: compute-optimized

spec:
  amiFamily: AL2
  role: "KarpenterNodeRole-${CLUSTER_NAME}"
  
  subnetSelector:
    karpenter.sh/discovery: "true"
  
  securityGroupSelector:
    karpenter.sh/discovery: "true"

  tags:
    Environment: production
    Workload: compute
    CostCenter: engineering

  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 200Gi
        volumeType: gp3
        iops: 3000
        throughput: 125
        deleteOnTermination: true
        encrypted: true

  detailedMonitoring: true
  capacityType: on-demand  # On-demand for stability
```

---

### GPU NodePool (for ML workloads)

```yaml
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: gpu-workloads
spec:
  template:
    metadata:
      labels:
        workload-type: gpu
        gpu: "true"

    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        
        # GPU requirement
        - key: nvidia.com/gpu
          operator: In
          values: ["1", "2"]
        
        - key: node.kubernetes.io/instance-type
          operator: In
          values: [
            "g4dn.xlarge",    # 1 GPU (NVIDIA T4)
            "g4dn.2xlarge",   # 1 GPU
            "g4dn.12xlarge",  # 8 GPUs
            "g5.xlarge",      # 1 GPU (NVIDIA A10G)
            "g5.2xlarge"      # 1 GPU
          ]
        
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]

      nodeClassRef:
        name: gpu-workloads

  limits:
    resources:
      cpu: 200
      memory: 800Gi
      nvidia.com/gpu: 16

  disruption:
    consolidateAfter: 5m
    expireAfter: 1440h
    budgets:
    - nodes: "1"  # Can only consolidate 1 GPU node at a time
      duration: 1h

  weight: 100

---
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: gpu-workloads

spec:
  amiFamily: AL2_NVIDIA  # NVIDIA driver pre-installed
  role: "KarpenterNodeRole-${CLUSTER_NAME}"
  
  subnetSelector:
    karpenter.sh/discovery: "true"
  
  securityGroupSelector:
    karpenter.sh/discovery: "true"

  tags:
    Environment: production
    Workload: ml
    ResourceType: gpu

  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 300Gi
        volumeType: gp3
        deleteOnTermination: true
        encrypted: true

  userData: |
    #!/bin/bash
    # Install NVIDIA device plugin
    echo "GPU node initialized"

  detailedMonitoring: true
  capacityType: spot  # Spot for cost savings
```

---

## <a name="pod-specs"></a>Pod Spec Examples

### Basic Pod with Resource Requests

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-app
  namespace: default
  labels:
    app: web-app
    tier: frontend

spec:
  # Pod affinity with Karpenter labels
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: workload-type
            operator: In
            values: ["general"]
      - weight: 50
        preference:
          matchExpressions:
          - key: karpenter.sh/capacity-type
            operator: In
            values: ["on-demand"]

  # Restart policy
  restartPolicy: Always

  # Termination grace period for graceful shutdown
  terminationGracePeriodSeconds: 30

  containers:
  - name: web-app
    image: myregistry/web-app:1.0.0
    imagePullPolicy: IfNotPresent

    ports:
    - name: http
      containerPort: 8080
      protocol: TCP

    # Resource requests (drives Karpenter provisioning)
    resources:
      requests:
        cpu: 250m        # Triggers node selection
        memory: 512Mi    # Triggers node selection
      limits:
        cpu: 500m        # Soft limit
        memory: 1Gi      # Soft limit

    # Environment variables
    env:
    - name: LOG_LEVEL
      value: "info"
    - name: PORT
      value: "8080"

    # Health checks
    livenessProbe:
      httpGet:
        path: /health
        port: http
      initialDelaySeconds: 10
      periodSeconds: 10
      timeoutSeconds: 2
      failureThreshold: 3

    readinessProbe:
      httpGet:
        path: /ready
        port: http
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 1
      failureThreshold: 2

    # Security context
    securityContext:
      runAsNonRoot: true
      runAsUser: 1000
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL

    volumeMounts:
    - name: tmp
      mountPath: /tmp
    - name: cache
      mountPath: /app/cache

  # Service account
  serviceAccountName: web-app

  # Volumes
  volumes:
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir:
      sizeLimit: 1Gi

---
# Deployment using above pod spec
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: default

spec:
  replicas: 3
  
  # Rolling update strategy
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: web-app

  template:
    metadata:
      labels:
        app: web-app
        tier: frontend

    spec:
      # Pod disruption budget (prevents too many pods from being disrupted)
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values: ["web-app"]
              topologyKey: kubernetes.io/hostname

      # Karpenter-friendly node affinity
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values: ["on-demand"]
              - key: node.kubernetes.io/instance-type
                operator: In
                values: ["t3.large", "t3.xlarge", "m5.large"]

      terminationGracePeriodSeconds: 30

      containers:
      - name: web-app
        image: myregistry/web-app:1.0.0
        imagePullPolicy: IfNotPresent

        ports:
        - name: http
          containerPort: 8080

        resources:
          requests:
            cpu: 250m
            memory: 512Mi
          limits:
            cpu: 500m
            memory: 1Gi

        livenessProbe:
          httpGet:
            path: /health
            port: http
          initialDelaySeconds: 10
          periodSeconds: 10

        readinessProbe:
          httpGet:
            path: /ready
            port: http
          initialDelaySeconds: 5
          periodSeconds: 5

        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL

        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /app/cache

      volumes:
      - name: tmp
        emptyDir: {}
      - name: cache
        emptyDir:
          sizeLimit: 1Gi

---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-app-pdb

spec:
  minAvailable: 2  # Always keep at least 2 pods running
  selector:
    matchLabels:
      app: web-app
```

---

### High-Memory Pod (triggers right-sized node)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: analytics-job
  labels:
    app: analytics
    workload-type: data

spec:
  # Karpenter will provision a node with sufficient memory
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: workload-type
            operator: In
            values: ["general"]

  restartPolicy: Never

  containers:
  - name: analytics
    image: myregistry/analytics:1.0.0

    resources:
      # These requests trigger Karpenter provisioning
      requests:
        cpu: 4        # 4 CPU cores
        memory: 16Gi  # 16GB memory
      limits:
        cpu: 8
        memory: 32Gi

    env:
    - name: JAVA_HEAP_SIZE
      value: "16g"
    - name: DATA_PATH
      value: "/data"

    volumeMounts:
    - name: data
      mountPath: /data

  volumes:
  - name: data
    emptyDir:
      sizeLimit: 100Gi

---
# StatefulSet with persistent storage
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database
  namespace: default

spec:
  serviceName: database
  replicas: 3

  selector:
    matchLabels:
      app: database

  template:
    metadata:
      labels:
        app: database
        workload-type: compute

    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values: ["database"]
            topologyKey: kubernetes.io/hostname

      terminationGracePeriodSeconds: 120

      containers:
      - name: database
        image: postgres:15-alpine
        imagePullPolicy: IfNotPresent

        ports:
        - name: postgres
          containerPort: 5432

        resources:
          requests:
            cpu: 2
            memory: 4Gi
          limits:
            cpu: 4
            memory: 8Gi

        env:
        - name: POSTGRES_DB
          value: "myapp"
        - name: POSTGRES_USER
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: username

        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - pg_isready -U postgres
          initialDelaySeconds: 30
          periodSeconds: 10

        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
          subPath: postgres

  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 100Gi
```

---

### GPU Pod (ML Workload)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ml-training-job
  labels:
    app: ml-training
    workload-type: gpu

spec:
  # Requires GPU node
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: nvidia.com/gpu
            operator: Exists  # Node must have GPU

  restartPolicy: Never

  containers:
  - name: training
    image: myregistry/ml-training:latest
    imagePullPolicy: IfNotPresent

    resources:
      requests:
        cpu: 8
        memory: 32Gi
        nvidia.com/gpu: 1  # Request 1 GPU
      limits:
        cpu: 16
        memory: 64Gi
        nvidia.com/gpu: 1

    env:
    - name: CUDA_VISIBLE_DEVICES
      value: "0"
    - name: BATCH_SIZE
      value: "128"

    volumeMounts:
    - name: data
      mountPath: /data
    - name: models
      mountPath: /models

  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: training-data
  - name: models
    persistentVolumeClaim:
      claimName: model-storage
```

---

## <a name="disruption"></a>Disruption Budget Configuration

```yaml
# Disruption budget for Karpenter-managed nodes
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: production
spec:
  template:
    spec:
      requirements:
      - key: karpenter.sh/capacity-type
        operator: In
        values: ["on-demand", "spot"]
      - key: node.kubernetes.io/instance-type
        operator: In
        values: ["t3.large", "m5.large", "c5.large"]
      nodeClassRef:
        name: default

  # Complex disruption budget
  disruption:
    # Consolidate every 30 seconds
    consolidateAfter: 30s

    # Expire nodes after 7 days
    expireAfter: 168h

    # Disruption budgets by time/day
    budgets:
    # During business hours: minimal disruption
    - nodes: "0"
      duration: 8h
      schedule: "9 17 * * mon-fri"
      timezone: "America/New_York"

    # Business hours: 10% of nodes can be disrupted
    - nodes: "10%"
      duration: 1h
      schedule: "5 9 * * mon-fri"
      timezone: "America/New_York"

    # After hours: 50% of nodes can be disrupted
    - nodes: "50%"
      duration: 4h
      schedule: "17 21 * * *"
      timezone: "America/New_York"

    # Weekends: no disruption (optional)
    - nodes: "0"
      schedule: "0 0 * * sat,sun"
      timezone: "America/New_York"

---
# Pod Disruption Budget (coordinates with Karpenter)
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: critical-service-pdb

spec:
  # At least 3 pods must be available
  minAvailable: 3
  selector:
    matchLabels:
      app: critical-service
      tier: backend

---
# More permissive PDB for non-critical workloads
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: non-critical-pdb

spec:
  # Can disrupt up to 25% of pods
  maxUnavailable: "25%"
  selector:
    matchLabels:
      app: batch-processor
      criticality: low
```

---

## <a name="templates"></a>Resource Templates

### Complete Production-Ready Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
  namespace: production
  labels:
    app: api-service
    version: v1

spec:
  replicas: 5

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: api-service

  template:
    metadata:
      labels:
        app: api-service
        version: v1
        workload-type: general
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8000"
        prometheus.io/path: "/metrics"

    spec:
      # Topology spread for multi-zone distribution
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: api-service

      # Pod affinity constraints
      affinity:
        # Prefer spreading across nodes
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values: ["api-service"]
              topologyKey: kubernetes.io/hostname

        # Prefer Karpenter nodes with on-demand capacity
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values: ["on-demand"]
          - weight: 50
            preference:
              matchExpressions:
              - key: karpenter.sh/instance-generation
                operator: Gte
                values: ["6"]

      # Service account
      serviceAccountName: api-service

      # Termination grace period
      terminationGracePeriodSeconds: 30

      # Security context (pod-level)
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 2000

      containers:
      - name: api-service
        image: myregistry.azurecr.io/api-service:v1.2.0
        imagePullPolicy: IfNotPresent

        ports:
        - name: http
          containerPort: 8000
          protocol: TCP
        - name: metrics
          containerPort: 9090
          protocol: TCP

        # Resource requests (drives Karpenter provisioning)
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1000m
            memory: 1Gi

        # Environment variables
        env:
        - name: NODE_ENV
          value: production
        - name: LOG_LEVEL
          value: info
        - name: PORT
          value: "8000"
        - name: METRICS_PORT
          value: "9090"

        # Config map references
        envFrom:
        - configMapRef:
            name: api-config
        - secretRef:
            name: api-secrets

        # Health checks
        livenessProbe:
          httpGet:
            path: /health/live
            port: http
          initialDelaySeconds: 15
          periodSeconds: 10
          timeoutSeconds: 2
          failureThreshold: 3

        readinessProbe:
          httpGet:
            path: /health/ready
            port: http
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 1
          failureThreshold: 2

        startupProbe:
          httpGet:
            path: /health/startup
            port: http
          failureThreshold: 30
          periodSeconds: 1

        # Container security context
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL

        # Volume mounts
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /app/cache

      # Init container for setup
      initContainers:
      - name: db-migrate
        image: myregistry.azurecr.io/api-service:v1.2.0
        imagePullPolicy: IfNotPresent
        command:
        - /app/migrate.sh
        env:
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: api-secrets
              key: db-host

      # Volumes
      volumes:
      - name: tmp
        emptyDir: {}
      - name: cache
        emptyDir:
          sizeLimit: 2Gi

---
# Pod Disruption Budget
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-service-pdb
  namespace: production

spec:
  minAvailable: 3
  selector:
    matchLabels:
      app: api-service

---
# Horizontal Pod Autoscaler (works with Karpenter)
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-service-hpa
  namespace: production

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-service

  minReplicas: 5
  maxReplicas: 20

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70

  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80

  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 30
```

---

## <a name="best-practices"></a>Best Practices

### 1. **Right-Size Resource Requests**

```yaml
✓ GOOD: Realistic requests
resources:
  requests:
    cpu: 250m      # 250 millicores
    memory: 256Mi  # 256 megabytes

✗ BAD: Over-provisioned requests
resources:
  requests:
    cpu: 1000m     # Wastes resources
    memory: 2Gi    # Wastes resources
```

### 2. **Use Multiple NodePools**

```yaml
# Benefits:
# - Different workload requirements
# - Cost optimization (Spot + On-demand)
# - Workload isolation
# - Scaling policies per workload type

NodePools:
├─ General (default workloads)
├─ Compute-optimized (batch jobs)
├─ Memory-optimized (in-memory databases)
├─ GPU (ML training)
└─ Spot (cost-sensitive batch)
```

### 3. **Implement Pod Disruption Budgets**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: service-pdb

spec:
  minAvailable: 2     # Always keep 2+ replicas
  selector:
    matchLabels:
      app: my-service

  # Allows Karpenter to consolidate while respecting availability
```

### 4. **Enable Consolidation**

```yaml
# Karpenter automatically removes underutilized nodes
disruption:
  consolidateAfter: 30s
  budgets:
  - nodes: "10%"  # Up to 10% of nodes can be consolidated
    duration: 5m
```

### 5. **Set Appropriate Limits**

```yaml
# Prevent single NodePool from consuming all resources
limits:
  resources:
    cpu: 1000
    memory: 1000Gi
    nvidia.com/gpu: 16
```

### 6. **Use Topology Spread Constraints**

```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels:
      app: my-app
```

### 7. **Monitoring Karpenter**

```yaml
# Karpenter exposes metrics on port 8080
# Prometheus scrape config:

scrape_configs:
- job_name: 'karpenter'
  static_configs:
  - targets: ['karpenter:8080']

# Key metrics:
# - karpenter_nodes_total_allocated_resources
# - karpenter_nodes_total_capacity
# - karpenter_pods_allocated
# - karpenter_consolidation_actions_performed
# - karpenter_disruption_actions_performed
```

### 8. **Cost Optimization Pattern**

```yaml
# Mix Spot and On-demand for cost savings
requirements:
- key: karpenter.sh/capacity-type
  operator: In
  values: ["spot", "on-demand"]

# NodePool weights for preference
# Production: Prefer on-demand (weight: 100)
# Dev: Prefer spot (weight: 50)
```

---

## Installation & Setup

```bash
# Install Karpenter using Helm
helm repo add karpenter https://charts.karpenter.sh
helm repo update

helm install karpenter karpenter/karpenter \
  --namespace karpenter --create-namespace \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::ACCOUNT_ID:role/KarpenterControllerRole-CLUSTER_NAME \
  --version 0.33.0

# Verify installation
kubectl get all -n karpenter

# Create NodePool
kubectl apply -f nodepool.yaml

# Deploy workload
kubectl apply -f deployment.yaml

# View nodes created by Karpenter
kubectl get nodes -L karpenter.sh/capacity-type

# Monitor Karpenter logs
kubectl logs -f -n karpenter -l app.kubernetes.io/name=karpenter
```

---

## Troubleshooting

```bash
# Check NodePool status
kubectl describe nodepool default

# View Karpenter events
kubectl get events -n karpenter --sort-by='.lastTimestamp'

# Check pod provisioning issues
kubectl describe pod <pod-name> | grep -A 20 "Events:"

# View Karpenter metrics
kubectl port-forward -n karpenter svc/karpenter 8080:8080
# Visit http://localhost:8080/metrics

# Check node consolidation
kubectl get nodes -L karpenter.sh/do-not-consolidate
```

---

## Summary

**Karpenter vs Cluster Autoscaler**:
- **Karpenter**: Faster provisioning, consolidation, better bin-packing
- **Cluster Autoscaler**: Traditional approach, more widely used

**Key Advantages**:
✅ Faster node provisioning (seconds vs minutes)
✅ Automatic consolidation removes idle nodes
✅ Intelligent bin-packing
✅ Supports multiple instance types
✅ Native Spot integration
✅ Fine-grained disruption control