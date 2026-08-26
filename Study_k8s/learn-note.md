# K8S学习笔记
## 第一部分：整体学习
这部分的学习只要是跟随<https://github.com/guangzhengli/k8s-tutorials>的课程进行学习，并在过程中记录一些学习笔记
### 准备工作
一、安装docker 没有遇到问题  
二、安装minikube  
1、minikube常用命令
- `minikube stop` 不会删除任何数据，只是停止 VM 和 k8s 集群。
- `minikube delete` 删除所有 minikube 启动后的数据。
- `minikube ip` 查看集群和 docker enginer 运行的 IP 地址。
- `minikube pause` 暂停当前的资源和 k8s 集群
- `minikube status` 查看当前集群状态
  
2、怎么确认minikube安装成功  
&emsp;&emsp;使用`minikube version`命令查看是否安装成功
