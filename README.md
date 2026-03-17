# 📦 Volumes & Persistent Storage Lab — Kubernetes (CKA Level)

## 👩‍💻 Student: Hadeer

## ⏱ Duration: 50 Minutes

## 📊 Total Score: 100 Points

---

## 📌 Overview

This lab demonstrates how to use different Kubernetes storage types:

* emptyDir
* hostPath
* PersistentVolume (PV)
* PersistentVolumeClaim (PVC)
* Multi-volume Pods

---

## 🧪 Part 1 — emptyDir & hostPath

### 🔹 Task 1: emptyDir

* Created a Pod with two containers:

  * Writer → writes timestamps to shared file
  * Reader → reads the same file
* Verified data sharing between containers
* Confirmed data is deleted after Pod recreation

---

### 🔹 Task 2: hostPath

* Mounted node directory `/tmp/webdata` into nginx container
* Created custom HTML file on node
* Verified access using curl inside the Pod
* Confirmed live update without restarting the Pod

---

## 💾 Part 2 — Persistent Storage

### 🔹 Task 3: PersistentVolume (PV)

* Created PV:

  * Name: `my-pv`
  * Capacity: 1Gi
  * Access Mode: ReadWriteOnce
  * Reclaim Policy: Retain

---

### 🔹 Task 4: PersistentVolumeClaim (PVC)

* Created PVC:

  * Name: `my-pvc`
  * Requested Storage: 500Mi
* Successfully bound PVC to PV

---

### 🔹 Task 5: Pod with PVC

* Created Pod using PVC
* Wrote file inside mounted path
* Deleted and recreated Pod
* Verified data persistence ✅

---

## 🔬 Part 3 — Multi-volume Pod

### 🔹 Task 6: Multi-volume Pod

* Created Pod with 3 volumes:

  * `emptyDir` → /tmp/cache
  * `PVC` → /data
  * `ConfigMap` → /etc/config
* Verified all mounts are working correctly
* Confirmed ConfigMap values inside container

---

## 📸 Screenshots

* Screenshot 01 → emptyDir shared data
* Screenshot 02 → hostPath HTML output
* Screenshot 03 → PV & PVC Bound
* Screenshot 04 → PVC data persistence
* Screenshot 05 → Multi-volume mounts

---

## ✅ Conclusion

This lab demonstrates how Kubernetes manages:

* Ephemeral storage (emptyDir)
* Node storage (hostPath)
* Persistent storage using PV & PVC
* Combining multiple storage types in one Pod

---

## 🚀 Repository

GitHub Repo:
https://github.com/HADRRT/lab-6.git

---
# lab-6
