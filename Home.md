Welcome to the coolstore-microservices wiki!

https://allcontributors.org/docs/en/emoji-key

Blazor => https://github.com/vietnam-devs/coolstore-microservices/tree/ce2a3e87c6665be2c36e14fcb1ea4a4f5e0a6274


# Azure Container Apps

![image](https://user-images.githubusercontent.com/422341/154425624-d4430c55-4697-4c3b-9f2e-a1d76038e3b6.png)

- Just like Cloud Run, ACA can [scale down to zero](https://aws.amazon.com/blogs/publicsector/scaling-zero-serverless-way-future-university-of-york/) which cannot do with ACI or AWS App Runner
  - Cloud Run => https://cloud.google.com/run/docs/about-instance-autoscaling

- Put YARP in front of services => https://github.com/bradygaster/ASPNETCoreWithYarpOnAzureContainerApps/tree/main/DotNetOnContainerApps.Proxy
- 

- Event-driven with Azure Service Bus, PubSub, and Event Grid => https://github.com/jeffhollan/container-apps-dotnet-eventing

# AWS App Runner
- https://docs.aws.amazon.com/apprunner/latest/dg/service-source-code-python.html

![image](https://user-images.githubusercontent.com/422341/154475726-10f55f37-b47b-4df8-ae09-5ce2db737ce8.png)

> You cannot scale it to zero, you need to have at least 1 instance, but you can stop it anytime to save cost. And only Node and Python are supported in Build mode

# Google Cloud Run
- https://cloud.google.com/run/docs/quickstarts/build-and-deploy/python

> Cloud Run suits best for 1 process (a.k.a. container) per instance, so if you need to run a sidecar container better go with GKE Autopilot. In addition, Cloud Run doesn't support messaging/eventing, so if your application needs to consume any Kafka topic or any kind of message-driven component, better go with GKE Autopilot. Now, about GKE Autopilot, if you need a scale-to-zero container you'd better go with a self-managed GKE cluster, because GKE Autopilot doesn't have support to Knative yet, not to mention Istio service mesh, etc.
