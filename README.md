# **Mini Project: Introduction to Configuration Management in Kubernetes with Kustomize on AWS**

## **Project Overview**

This project introduces learners to **Kubernetes configuration management** using **Kustomize**, with deployment on **Amazon Elastic Kubernetes Service (EKS)**. The goal is to understand the **base and overlay structure** in Kustomize, apply environment-specific customizations, and deploy these configurations to a managed Kubernetes cluster in AWS. The project will be executed **step-by-step**, starting with directory and file setup, then progressing to resource creation, customization, and cloud deployment.

## **Project Goals and Objectives**

### **Goals**

* Build a foundational understanding of Kustomize concepts and workflow.
* Apply configuration management practices to Kubernetes manifests.
* Deploy and manage Kubernetes workloads on AWS EKS.

### **Objectives**

* Learn Kustomize directory structure (base, overlays, kustomization.yaml).
* Implement environment-specific configuration customizations.
* Deploy Kustomize-managed workloads to AWS EKS.
* Verify and troubleshoot deployments.

## **Prerequisites**

Before starting, ensure the following are in place:

* Basic knowledge of Kubernetes concepts (pods, deployments, services).
* Understanding of YAML syntax.
* Familiarity with AWS cloud services, especially EKS.
* AWS CLI installed and configured.
* `kubectl` and `eksctl` installed on your local machine.
* Kustomize (built into `kubectl` by default in recent versions).

## **Project Deliverables**

By the end of the project, you will have:

1. A complete Kustomize configuration with base and overlay directories.
2. Kubernetes manifests customized for development and production environments.
3. A deployed application running on AWS EKS.
4. Documentation detailing each step and configuration.

## **Tools & Technologies Used**

* **Kubernetes** – Orchestrating containerized workloads.
* **Kustomize** – Kubernetes configuration customization.
* **AWS EKS** – Managed Kubernetes service.
* **eksctl** – CLI for creating and managing EKS clusters.
* **kubectl** – Kubernetes command-line tool.
* **AWS CLI** – Command-line interface for AWS services.

## **Project Components**

* **Base Configuration** – Generic Kubernetes manifests.
* **Overlays** – Environment-specific configurations (dev, prod).
* **Kustomization Files** – YAML files linking and customizing resources.
* **AWS EKS Cluster** – Target environment for deployments.

## **Task 1 – Creation of Project Directory, Sub-directories, and Empty Files**

### **Description**

In this task, we will create the **project directory structure** for our Kustomize-based Kubernetes project. This includes setting up **base configurations**, **environment-specific overlays** (dev & prod), and creating placeholder YAML files that we will populate in the next tasks. We will also prepare the project root with a README and an image folder for documentation.

### **Steps**

1. **Create the root project directory**

```bash
mkdir myapp
```

2. **Navigate into the project directory**

```bash
cd myapp
```

3. **Create the `base` directory**

```bash
mkdir base
```

4. **Create the `overlays` directory with `dev` and `prod` subdirectories**

```bash
mkdir -p overlays/dev overlays/prod
```

5. **Create empty placeholder files in `base`**

```bash
touch base/deployment.yaml base/kustomization.yaml
```

6. **Create empty placeholder files in `overlays/dev`**

```bash
touch overlays/dev/kustomization.yaml overlays/dev/replica_count.yaml
```

7. **Create empty placeholder files in `overlays/prod`**

```bash
touch overlays/prod/kustomization.yaml overlays/prod/replica_count.yaml
```

8. **Create README.md file and images folder in the root directory**

```bash
touch README.md
mkdir images
```

9. **Verify the directory and file structure**

```bash
tree .
```

**Output:**

```
myapp/
├── base/
│   ├── deployment.yaml
│   └── kustomization.yaml
├── overlays/
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── replica_count.yaml
│   └── prod/
│       ├── kustomization.yaml
│       └── replica_count.yaml
├── README.md
└── images/
```

## **Task 2 – Define a Basic Deployment in Base and Create Base Kustomization File**

### **Objective**

Create the core Kubernetes deployment manifest for a simple NGINX server in the `base/` directory and set up the `kustomization.yaml` to reference this deployment.


### **Steps**

1. **Open or create `base/deployment.yaml`** and add the following Kubernetes deployment manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```

2. **Open or create `base/kustomization.yaml`** and add the following to reference the deployment resource:

```yaml
resources:
- deployment.yaml
```

3. **Verify the files have been saved correctly.**

4. (Optional) **Validate your YAML files using tools like `kubectl` dry-run or YAML linters.**


## **Task 3 – Create Development Overlay to Customize Replica Count**

### **Objective**

Create the `dev` overlay configuration that references the base and applies a patch to increase the number of replicas to 3.

### **Steps**

1. **Create `overlays/dev/replica_count.yaml`** with the following content to patch the replica count:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
```

2. **Edit `overlays/dev/kustomization.yaml`** to reference the base and the patch:

```yaml
bases:
- ../../base

patchesStrategicMerge:
- replica_count.yaml
```

3. **Verify your files**.

4. **Test the overlay locally** (optional):
   Run this command from the root project directory to see the full manifest output after applying the overlay:

```bash
kubectl kustomize overlays/dev/
```

This should output the deployment manifest with `replicas: 3`.

**Screenshot:** kubectl kustomize overlays/dev/
![kubectl kustomize overlays/dev/](./images/1.kubectl_kustomize_ovelays_dev.png)

## **Task 4 – Create Production Overlay with Patch**

### **Objective**

Set up the `prod` overlay directory, referencing the base configuration, and apply a patch to customize the deployment (e.g., set replicas to 2 for production).

### **Steps**

1. **Create `overlays/prod/replica_count.yaml`** with the following content:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
```

2. **Create or update `overlays/prod/kustomization.yaml`** to include the base resource and the patch:

```yaml
resources:
- ../../base

patches:
- path: replica_count.yaml
```

3. **Verify the prod overlay by running:**

```bash
kubectl kustomize overlays/prod/
```

The output should be the deployment manifest with `replicas: 2` as specified in the patch.

**Screenshot:** kubectl kustomize overlays/prod/
![kubectl kustomize overlays/prod/](./images/2.kubectl_kustomize_ovelays_prod.png)

## **Task 5 – Add Service Resource to Base Configuration**

### **Objective**

Create a Service in the `base/` directory that exposes the NGINX deployment on port 80.

### **Steps**

1. **Create `base/service.yaml`** with the following content:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

2. **Update `base/kustomization.yaml`** to include the service resource by adding it under `resources`:

```yaml
resources:
- deployment.yaml
- service.yaml
```

3. **Verify your files are saved correctly.**

4. **Test the base kustomize output**:

```bash
kubectl kustomize base/
```

You should see both the Deployment and Service manifests outputted together.

**Screenshot:** kubectl kustomize base/
![kubectl kustomize base/](./images/3.kubectl_kustomize_base.png)

## **Task 6 – Create EKS Cluster and Deploy Kustomize Configuration**

### **Objective**

Set up an Amazon EKS cluster using `eksctl`, verify your tools, and deploy your Kustomize-managed Kubernetes manifests to it.

### **Steps**

#### **1. Verify prerequisites are installed**

Before creating the cluster, make sure AWS CLI, `kubectl`, and `eksctl` are installed and configured.

```bash
aws --version
aws configure
kubectl version --client
eksctl version
```

**Screenshot:** --versions
![--versions](./images/4.installed_version.png)

* **`aws --version`** → Confirms AWS CLI is installed.
* **`aws configure`** → Configures AWS credentials (Access Key, Secret Key, default region, output format).
* **`kubectl version --client`** → Checks `kubectl` client version.
* **`eksctl version`** → Checks `eksctl` version.

#### 2. Create the EKS Cluster

Run this command to create your cluster:

```bash
eksctl create cluster --name my-kustomize-cluster --version 1.33 --region us-east-1 --nodegroup-name my-nodes --node-type t2.medium --nodes 3
```

Below is the full output from my Git Bash terminal during the cluster creation process:

```
Holuphilix@Holuphilix MINGW64 ~/Documents/DevOps_WorkSpace_ Projects/DAREY.IO_PROJECTS/myapp
$
tial managed nodegroup
2025-08-09 23:20:50 [ℹ]  if you encounter any issues, check CloudFormation console or try 'eksctl utils describe-stacks --region=us-east-1 --cluster=my-kustomize-cluster'
2025-08-09 23:20:50 [ℹ]  Kubernetes API endpoint access will use default of {publicAccess=true, privateAccess=false} for cluster "my-kustomize-cluster" in "us-east-1"
2025-08-09 23:20:50 [ℹ]  CloudWatch logging will not be enabled for cluster "my-kustomize-cluster" in "us-east-1"
2025-08-09 23:20:50 [ℹ]  you can enable it with 'eksctl utils update-cluster-logging --enable-types={SPECIFY-YOUR-LOG-TYPES-HERE (e.g. all)} --region=us-east-1 --cluster=my-kustomize-cluster'
2025-08-09 23:20:50 [ℹ]  default addons vpc-cni, kube-proxy, coredns, metrics-server were not specified, will install them as EKS addons
2025-08-09 23:20:50 [ℹ]
2 sequential tasks: { create cluster control plane "my-kustomize-cluster",
    2 sequential sub-tasks: {
        2 sequential sub-tasks: {
            1 task: { create addons },
            wait for control plane to become ready,
        },
        create managed nodegroup "my-nodes",
    }
}
2025-08-09 23:20:50 [ℹ]  building cluster stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:20:55 [ℹ]  deploying stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:21:25 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:21:59 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:23:04 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:24:07 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:25:09 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:26:10 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:27:13 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:28:15 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:29:17 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:30:21 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-cluster"
2025-08-09 23:30:39 [!]  recommended policies were found for "vpc-cni" addon, but since OIDC is disabled on the cluster, eksctl cannot configure the requested permissions; the recommended way to provide IAM permissions for "vpc-cni" addon is via pod identity associations; after addon creation is completed, add all recommended policies to the config file, under `addon.PodIdentityAssociations`, and run `eksctl update addon`
2025-08-09 23:30:39 [ℹ]  creating addon: vpc-cni
2025-08-09 23:30:40 [ℹ]  successfully created addon: vpc-cni
2025-08-09 23:30:41 [ℹ]  creating addon: kube-proxy
2025-08-09 23:30:42 [ℹ]  successfully created addon: kube-proxy
2025-08-09 23:30:43 [ℹ]  creating addon: coredns
2025-08-09 23:30:44 [ℹ]  successfully created addon: coredns
2025-08-09 23:30:45 [ℹ]  creating addon: metrics-server
2025-08-09 23:30:46 [ℹ]  successfully created addon: metrics-server
2025-08-09 23:33:08 [ℹ]  building managed nodegroup stack "eksctl-my-kustomize-cluster-nodegroup-my-nodes"
2025-08-09 23:33:12 [ℹ]  deploying stack "eksctl-my-kustomize-cluster-nodegroup-my-nodes"
2025-08-09 23:33:12 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-nodegroup-my-nodes"
2025-08-09 23:33:45 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-nodegroup-my-nodes"
2025-08-09 23:34:38 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-nodegroup-my-nodes"
2025-08-09 23:36:30 [ℹ]  waiting for CloudFormation stack "eksctl-my-kustomize-cluster-nodegroup-my-nodes"
2025-08-09 23:36:30 [ℹ]  waiting for the control plane to become ready
2025-08-09 23:36:41 [✔]  saved kubeconfig as "C:\\Users\\oluph\\.kube\\config"
2025-08-09 23:36:41 [ℹ]  no tasks
2025-08-09 23:36:41 [✔]  all EKS cluster resources for "my-kustomize-cluster" have been created
2025-08-09 23:36:44 [ℹ]  nodegroup "my-nodes" has 3 node(s)
2025-08-09 23:36:44 [ℹ]  node "ip-192-168-3-211.ec2.internal" is ready
2025-08-09 23:36:44 [ℹ]  node "ip-192-168-33-19.ec2.internal" is ready
2025-08-09 23:36:44 [ℹ]  node "ip-192-168-48-49.ec2.internal" is ready
2025-08-09 23:36:44 [ℹ]  waiting for at least 3 node(s) to become ready in "my-nodes"
2025-08-09 23:36:45 [ℹ]  nodegroup "my-nodes" has 3 node(s)
2025-08-09 23:36:45 [ℹ]  node "ip-192-168-3-211.ec2.internal" is ready
2025-08-09 23:36:45 [ℹ]  node "ip-192-168-33-19.ec2.internal" is ready
2025-08-09 23:36:45 [ℹ]  node "ip-192-168-48-49.ec2.internal" is ready
2025-08-09 23:36:45 [✔]  created 1 managed nodegroup(s) in cluster "my-kustomize-cluster"
2025-08-09 23:37:06 [ℹ]  kubectl command should work with "C:\\Users\\oluph\\.kube\\config", try 'kubectl get nodes'
2025-08-09 23:37:06 [✔]  EKS cluster "my-kustomize-cluster" in "us-east-1" region is ready
```
* Creates an EKS cluster named `my-kustomize-cluster` with **3 `t2.medium` nodes**.
* This process can take several minutes.
**Note:**

    - This process usually takes 15–25 minutes to complete.

    - During this time, AWS will create the VPC, subnets, IAM roles, the EKS control plane, and worker nodes.

    - Once completed, your kubeconfig will be automatically updated so you can start using kubectl to interact with the cluster.

#### **3. Verify your cluster is ready**

```bash
kubectl get svc
```

If you see Kubernetes services without errors, you’re connected.

**Screenshot:** kubectl get svc
![kubectl get svc](./images/5.kubectl_get_svc.png)

#### **4. Deploy your Kustomize configuration**

**For Dev environment:**

```bash
kubectl apply -k overlays/dev/
```

**For Prod environment:**

```bash
kubectl apply -k overlays/prod/
```

**Screenshot:** kubectl apply -k overlays dev/ & prod/
![kubectl apply -k overlays dev/ & prod/](./images/6.kubectl_ovelays_dev_prod.png)

#### **5. Verify deployment**

```bash
kubectl get all
```

**Screenshot:** kubectl get all
![kubectl get all](./images/7.kubectl_get_all.png)

#### **6. Clean up resources when done**

```bash
kubectl delete -k overlays/dev/
eksctl delete cluster --name my-kustomize-cluster
```

## **Version Control & GitHub Deployment**

After completing the Kubernetes Kustomize project locally, we push it to a remote GitHub repository for version control and collaboration.

```bash
# Initialize Git
git init
```

```bash
# Add all project files
git add .
```

```bash
# Commit changes with a descriptive message
git commit -m "Initial commit - Kubernetes Kustomize on AWS project"
```

```bash
# Add the remote repository (replace with your repo URL)
git remote add origin https://github.com/Holuphilix/myapp.git
```

```bash
# Push to GitHub
git branch -M main
git push -u origin main
```

**Verify on GitHub**:

* Navigate to your repository URL in the browser.
* Ensure all files and directories (`base/`, `overlays/dev/`, `overlays/prod/`, `README.md`, images) are visible.

## **Conclusion**

In this project, we successfully implemented **Kustomize** to manage Kubernetes configurations for multiple environments (**dev** and **prod**).
We started by creating a **base configuration** containing the Deployment manifest, then used **overlays** to customize resource values such as replica counts.
This approach makes Kubernetes configuration **modular, reusable, and environment-specific**.
Finally, we deployed the configurations to an **Amazon EKS** cluster using `kubectl` and validated the deployment.

Key achievements:

* Learned the **base-overlay pattern** in Kustomize.
* Created patches to modify configuration for different environments.
* Integrated with **AWS EKS** for real-world deployment.
* Used **Git & GitHub** for version control and collaboration.

## **Author**

**Philip Oluwaseyi Oludolamu**
DevOps Engineer | Cloud & Infrastructure Enthusiast
📧 Email: [oluphilix@gmail.com](mailto:oluphilix@gmail.com)
📍 Based in Northern Cyprus | Aspiring to work in the USA IT industry
🔗 [LinkedIn](https://www.linkedin.com/in/philip-oludolamu)
