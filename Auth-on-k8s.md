# Libs
- [k8s-auth-client](https://github.com/vimond/k8s-auth-client) - auth client for k8s

# Articles
- [mTLS - Securing Microservice Architecture with Mutual TLS Authentication](https://www.slideshare.net/lmeirosu/mtls-securing-microservice-architecture-with-mutual-tls-authentication)
- [Transparently Securing Kafka, Istio-style, with up to 300% Higher Performance than Native TLS in Microservice Environments](https://medium.com/jayanthg/transparently-securing-kafka-istio-style-with-up-to-300-higher-performance-than-native-tls-in-aa95731b5d40)
- [Comparing Kubernetes Authentication Methods](https://medium.com/@etienne_24233/comparing-kubernetes-authentication-methods-6f538d834ca7)
- [Protect Kubernetes Dashboard with OpenID Connect](https://itnext.io/protect-kubernetes-dashboard-with-openid-connect-104b9e75e39c)
- [Step by step guide to integrate LDAP with Kubernetes](https://medium.com/@pmvk/step-by-step-guide-to-integrate-ldap-with-kubernetes-1f3fe1ec644e)
- [ASP.Net Core & Angular OpenID Connect using Keycloak](https://medium.com/@xavier.hahn/asp-net-core-angular-openid-connect-using-keycloak-6437948c008)
- 

# Issues
1. The first time, when we deployed on AKS we might get an exception about the permission with `tiller`

```
> kubectl create serviceaccount tiller --namespace kube-system  
> kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller  
> helm init --upgrade --service-account tiller  
> helm repo update  
> helm install stable/nginx-ingress --namespace kube-system
```

Reference at https://stackoverflow.com/questions/50309012/deploy-nginx-ingress-in-aks-without-rbac-issue
