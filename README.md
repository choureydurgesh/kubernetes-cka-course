# Kubernetes from Zero to CKA

A hands-on course in 12 parts, from "what is a container" to repairing a broken cluster. Every part has a lesson and practice scenarios. It follows the CKA exam topics and ends with a capstone project.

## How to use this repository

1. Work through the parts in order. Plan 8-10 hours a week; the course takes about 8-10 weeks.
2. Type every command yourself. Do not copy and paste.
3. Do the scenarios before you look at hints.
4. Tick the box below when you finish a part (edit this file and commit).
5. Keep your own notes and solved manifests in a `my-work/` folder in each part.

## Progress

- [ ] [Part 0: How this course works and your free lab](00-setup/README.md)
- [ ] [Part 1: Core concepts and architecture](01-core-concepts/README.md)
- [ ] [Part 2: kubectl and Pods](02-kubectl-and-pods/README.md)
- [ ] [Part 3: Workloads](03-workloads/README.md)
- [ ] [Part 4: Configuration, probes and resources](04-configuration/README.md)
- [ ] [Part 5: Scheduling](05-scheduling/README.md)
- [ ] [Part 6: Services, Ingress, DNS and NetworkPolicy](06-services-and-networking/README.md)
- [ ] [Part 7: Storage](07-storage/README.md)
- [ ] [Part 8: Security and RBAC](08-security-and-rbac/README.md)
- [ ] [Part 9: Cluster administration with kubeadm, etcd and upgrades](09-cluster-admin/README.md)
- [ ] [Part 10: Troubleshooting break-and-fix scenarios](10-troubleshooting/README.md)
- [ ] [Part 11: Advanced topics and what comes next](11-advanced/README.md)

## Suggested schedule

| Weeks | Parts |
| --- | --- |
| 1 | 00 Setup, 01 Core concepts |
| 2 | 02 kubectl and Pods |
| 3 | 03 Workloads, 04 Configuration |
| 4 | 05 Scheduling, 06 Services and networking |
| 5 | 07 Storage, 08 Security and RBAC |
| 6 | 09 Cluster administration |
| 7 | 10 Troubleshooting |
| 8 | 11 Advanced topics, capstone, timed drills |

After the course: book the CKA exam and use the two killer.sh sessions that come with it. Check the current exam curriculum at https://github.com/cncf/curriculum first.

## Notes

- Commands were written for a recent Kubernetes release and tested only by reading. If a command or image tag fails, fix it and open a commit. Check the official docs at https://kubernetes.io/docs/.
- Free labs: kind on your laptop and https://killercoda.com/.
