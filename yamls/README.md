#  Kubernetes Assignment 7

##  Overview

This repository contains the implementation of **Kubernetes Assignment 7**, covering core scheduling concepts, node constraints, taints & tolerations, affinity rules, QoS classes, DaemonSets, and Static Pods.

All tasks were implemented and verified using **Minikube** and **kubectl**.

---

##  Project Structure

```
k8s-assignment-7/
│
├── yamls/                # All Kubernetes YAML manifests
│   ├── task1-pod.yaml
│   ├── task2-selector.yaml
│   ├── task2-pending.yaml
│   ├── task3-toleration.yaml
│   ├── task4-affinity.yaml
│   ├── task5-guaranteed.yaml
│   ├── task5-burstable.yaml
│   ├── task5-besteffort.yaml
│   ├── task6-daemonset.yaml
│
├── k8s_proof.txt        # Output of verification commands
└── README.md            # Project documentation
```

---

##  Tools & Technologies

* Kubernetes
* Minikube
* kubectl
* YAML

---

##  Tasks Implementation

### 🔹 Task 1: nodeName Scheduling

* A Pod was pinned to a specific node using `spec.nodeName`.
* Verified that the Pod runs on the exact node.

---

### 🔹 Task 2: NodeSelector

* Node labeled with `env=lab`.
* Pod scheduled using `nodeSelector`.
* After removing label → Pod remains in **Pending** state.

---

### 🔹 Task 3: Taints & Tolerations

* Tested all taint effects:

  * `NoSchedule`
  * `PreferNoSchedule`
  * `NoExecute`
* Verified pod eviction behavior.
* Created pod with toleration to allow scheduling.

---

### 🔹 Task 4: Node Affinity

* Implemented:

  * **Required affinity** (hard constraint)
  * **Preferred affinity** (soft constraint)
* Observed scheduling behavior with and without labels.

---

### 🔹 Task 5: QoS Classes

Created three pods:

* **Guaranteed**
* **Burstable**
* **BestEffort**

Verified QoS classification using:

```
kubectl describe pod <pod-name>
```

---

### 🔹 Task 6: DaemonSet

* Deployed a DaemonSet.
* Verified that one pod runs per node.

---

### 🔹 Task 7: Static Pod

* Created a static pod via:

```
/etc/kubernetes/manifests/
```

* Verified:

  * Auto recreation after deletion
  * Manual deletion via manifest removal

---

##  Verification

All required verification commands were executed and their outputs were saved in:

```
k8s_proof.txt
```

---

##  How to Run

```bash
minikube start
kubectl apply -f yamls/
```

---

##  Author

**Fatma Osman Mahmoud**
Computer Science Student | DevOps Enthusiast

---

##  Notes

* All tasks were tested locally using Minikube.
* Some behaviors (like eviction) depend on node conditions and may vary slightly.

---
