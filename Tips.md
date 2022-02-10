# EKS
## eksctl
### provisioning
```
$ eksctl delete cluster -f cluster.yaml
```
### delete cluster
```
$ eksctl delete cluster -f cluster.yaml
```
### create iam role
```
$  eksctl create iamidentitymapping --cluster  <clusterName> --region=<region> --arn arn:aws:iam::123456:role/testing --group system:masters --username admin
```


<details>
    <summary>Reference</summary>

- [Creating and managing clusters](https://eksctl.io/usage/creating-and-managing-clusters/#creating-and-managing-clusters)
- [Manage IAM users and roles](https://eksctl.io/usage/iam-identity-mappings/#manage-iam-users-and-roles)


</details>