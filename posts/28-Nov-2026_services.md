<!-- ## The Exposer - Services

In the last blog, we discussed about different built-in workload resources in kubernetes. Towards the end of the blog, we briefly introduced the concept of a Service in kubernetes. To make our application discoverable to users or to other applications reliably we use `Service` API to expose the application. In this blog, we will delve into Services and look into its different types. 

A `Service` object (created using `Service` API) defines a set of logical end-points and a policy for how to reach them. Usually, the **endpoints would be pods** whose labels match the selector labels that we specify while creating the service object. The info related endpoints are stored in `EndpointSlice` objects. Kubernetes automatically creates one or more `EndpointSlice` objects for a service that has selector labels specified. The `EndpointSlice` group network endpoints together by unique combinations of IP family, protocol, port number, and Service name. Changes in the endpoint (eg: when pod is replaced or becomes unready) will actively tracked by kubernetes and `EndpointSlice` are updated. It should be noted a service could be also created without a selector labels. In such cases, we have to add the `EndpointSlice` object manually and connect to the appropriate service. 

The `Service` API also allow us to specify the type of the service we want. The accessibilty needs of our application often determines the Service type we should choose. Based on our needs we can make an application accesible only within the cluster or from outside. The figure 1 depicts distinction between different service type which we briefly discuss in the next section.

#### Service types

![image](../images/quantum-services-playground/service-types.svg)

When we create a standard service without explictly specifying a type a service with ClusterIP is getting created. The ClusterIP is called a virtual IP since there will be no actual server/network-card listening to that IP Address. Usually on every node, there is a kubernetes node component called `kube-proxy`. It watches over the services and `EndpointSlices` and write pack-forwarding rules in to node's kernel [2]. When a pod sends a request to the Service's IP and port, the kernel catches it and forward it to the backend pod IP address. Despite the name, kube-proxy doesn't sit in the path of the traffic. It just keeps the rules up to date. This type of services are called `ClusterIP` type and they are only accesible within the cluster. 


To expose our service to outside user/application the easiest and direct approach is to create a service of `NodePort` type. `NodePort` services is built on top of `ClusterIP`. The main difference is that they reserve certain ports (default: 30000-32767) in each node which could be used for external communication. The `kube-proxy` create the required configuration to forward the traffic received on the `<NodeIP:NodePort>` address to the appropriate endpoint [1]. However, `NodePort` services are rarely used for complex and production ready applications. This is mainly because of limitations such as the number of ports we can use, the need to reserve one port per service, and the need to keep track of node IP address changes. 

The limitations of `NodePort` services can be addressed to a certain extent by putting a load balancer in front of them. A load balancer is a networking device or software service that sits between users and our application and distributes incoming traffic across multiple backends. To get one, we simply set the service type to `LoadBalancer`. Kubernetes then asks the cloud provider to create an external load balancer for us (e.g., AWS Elastic Load Balancing, Google Cloud Load Balancing) and connects it to our service. Since `LoadBalancer` services are built on top of `NodePort`, the load balancer typically forwards traffic to the nodes, and from there it reaches the backend pods just like before.

Having an external load balancer to manage the traffic is good enough solution while dealing with only a single service. However, when the number of services to be managed increases, we need to had have one load balancer per service. Thus this approach is not scalable since we have to pay for each load balancer from the cloud provider [3]. Moreover, the load balancers created for `LoadBalancer` services usually work at Layer 4 (Transport layer) routing. These type of routing is fast and have minimal overhead. The routing decisions will be straight forward and only look into the IP address and ports. However, if we require smart routing decisions based on the contents of the request (header, url, cookies etc), then we would require Layer 7 (Application Layer) routing. Layer 7 routing is handled by `Ingress` [4] and its successor, the `Gateway API` [5]. Both can route requests based on details like the hostname, path, or headers, which lets a single entry point serve several services behind one URL.


Till now, while discussing the service types we implictly assumed the our application to be stateless. Every service type we discussed is built upon `ClusterIP` and the `kube-proxy` route incoming traffic to one of the healthy pod. This kind of routing would work if the application is stateless (for instance, custom transpiler service). However, the calibration as service example, we have a pod per device. Even though we want all the pods to exposed with a common service, we don't want the requests to be routed to arbitrary pod. The requests will be device specific and it should be routed to correct backend pod. In such cases, we use a special type of called Headless Service.

Headless service is of `ClusterIP` type, however we will configure the Cluster IP address to be None. Thus, the routing and packet forwarding will not be implemented using Virtual IP or proxies. When combined with statefulsets, each pod will have a unique DNS name (`<pod_name>.<svc_name>.<namespace>.svc.cluster.local`). For normal service,`kube-proxy` mediates the routing and for headless services, the cluster DNS (e.g. CoreDNS) resolves names directly to pod IPs, and the client connects to the pod itself. A headless only lets each pod be reached by its own DNS name from inside the cluster. To expose it outside, something in front has to read each request (for example, the device ID) and send it to the right pod. Routing by request content is the Layer 7 routing we discussed earlier. -->

<!-- 
By default, when we create a service without explict type it will be assigned `ClusterIP` type and are only accessible to pods/services with in the same cluster.  

One thing to be noted is that, since the headless service a variant of ClusterIP for clients outside the cluster to access the service, we need to expose it with ingress or gateway-api.

To expose it outside, something in front has to read each request (for example, the device ID) and send it to the right pod. Routing by request content is the Layer 7 routing we discussed earlier. 
-->

<!-- ## The Exposer: Services -->

In the last blog, we discussed the different built-in workload resources in Kubernetes. Towards the end, we briefly introduced the concept of a `Service`. To make our application reliably discoverable by users or other applications, we expose it using the Service API. In this blog, we will delve into Services and look at their different types.

A Service object (created using the Service API) defines a set of logical endpoints and a policy for how to reach them. Usually, the **endpoints are pods** whose labels match the selector labels we specify while creating the Service. Information about these endpoints is stored in `EndpointSlice` objects. Kubernetes automatically creates one or more EndpointSlice objects for a Service that has selector labels. An EndpointSlice groups network endpoints by unique combinations of IP family, protocol, port number, and Service name. Kubernetes actively tracks changes in the endpoints (e.g. when a pod is replaced or becomes unready) and updates the EndpointSlice objects. Note that a Service can also be created without selector labels. In such cases, we have to create the EndpointSlice object manually and connect it to the appropriate Service.

The Service API also allows us to specify the type of Service we want. The accessibility needs of our application often determine the type we should choose. Depending on these needs, we can make an application accessible only within the cluster or from outside. Figure 1 shows the distinction between the different Service types. We discuss them briefly in the next section.

### Service types

<!-- ![service-types](../images/quantum-services-playground/service-types.svg) -->

<figure>
    <img src="../images/quantum-services-playground/service-types.svg"
         alt="service-types">
     <figcaption style="text-align: center; font-weight: bold;">
        Fig 1: Comparison between the different Service types in Kubernetes.
    </figcaption>
</figure>

If we create a Service without explicitly specifying a type, Kubernetes creates a `ClusterIP` Service. It is accessible only within the cluster. The ClusterIP is called a virtual IP because no actual server or network card listens on that address. Every node usually runs a Kubernetes component called `kube-proxy`. It watches the Services and EndpointSlices, and writes packet-forwarding rules into the node's kernel [2]. When a pod sends a request to the Service's IP and port, the kernel catches it. It then forwards the request to the IP address of a backend pod. Despite its name, kube-proxy does not sit in the path of the traffic. It only keeps the rules up to date.

To expose a Service to outside users or applications, the easiest and most direct approach is a `NodePort` Service. It is built on top of ClusterIP. The main difference is that it reserves a port (default range: 30000-32767) on each node for external communication. kube-proxy creates the required configuration to forward traffic received at `<NodeIP>:<NodePort>` to the appropriate endpoint [1]. However, NodePort Services are rarely used for complex, production-ready applications. This is mainly because of three limitations. The number of available ports is limited. One port must be reserved per Service. We also have to keep track of changes in node IP addresses.

The limitations of NodePort Services can be addressed, to a certain extent, by putting a load balancer in front of them. A load balancer is a networking device or software service. It sits between users and our application and distributes incoming traffic across multiple backends. To get one, we simply set the Service type to `LoadBalancer`. Kubernetes then asks the cloud provider to create an external load balancer for us (e.g. AWS Elastic Load Balancing, Google Cloud Load Balancing) and connects it to our Service. Since LoadBalancer Services are built on top of NodePort, the load balancer typically forwards traffic to the nodes. From there, it reaches the backend pods just like before.

An external load balancer is a good solution when dealing with a single Service. However, as the number of Services grows, we need one load balancer per Service. This approach does not scale, since we pay the cloud provider for each load balancer [3].

Moreover, the load balancers created for LoadBalancer Services usually work at Layer 4 (Transport layer). This type of routing is fast and has minimal overhead. The routing decisions are straightforward, as they only look at IP addresses and ports. However, if we need smarter routing decisions based on the contents of the request (headers, URL, cookies etc.), we require Layer 7 (Application layer) routing. Layer 7 routing is handled by `Ingress` [4] and its successor, the `Gateway API` [5]. Both can route requests based on details like the hostname, path, or headers. This lets a single entry point serve several Services behind one URL.

So far, while discussing Service types, we implicitly assumed our application to be stateless. Every Service type we discussed is built on ClusterIP, and kube-proxy routes incoming traffic to one of the healthy pods. This works for a stateless application (for instance, our transpiler service). However, our calibration-as-a-service example has one pod per device. We want to expose all the pods through a common Service. But we do not want requests to be routed to an arbitrary pod. Requests will be device-specific, so each one must reach the correct backend pod. For such cases, we use a special type of Service called a **Headless Service**.

A Headless Service is of ClusterIP type, but we set the ClusterIP to `None`. Thus, routing and packet forwarding are not implemented using a virtual IP or proxies. When combined with `StatefulSets`, each pod gets a unique DNS name (`<pod_name>.<svc_name>.<namespace>.svc.cluster.local`). For a normal Service, kube-proxy mediates the routing. For a Headless Service, the cluster DNS (e.g. CoreDNS) resolves names directly to pod IPs, and the client connects to the pod itself.

A Headless Service only lets each pod be reached by its own DNS name from inside the cluster. To expose the pods outside, something in front has to read each request (for example, the device ID) and send it to the right pod. This is exactly the Layer 7 routing we discussed earlier.

With this, we have covered the application developer's view of Kubernetes. We know how to run applications in pods, manage them with workload resources, and expose them using Services. But a question remains. How do we tell Kubernetes what we need? So far, we have described our needs only in words. Kubernetes expects them in a specific written form. In the next blog, we will look at the Kubernetes manifest, which is how we manifest our needs. After that, we will go beyond the developer's view. We will explore the architecture of a Kubernetes cluster and see how it turns those needs into reality.


**References**

[1] [Virtual IPs and Service Proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/#proxy-modes)


[2]  [Stack Overflow Discussion](https://stackoverflow.com/questions/65887993/when-to-choose-loadbalancer-over-nodeport-service-typeor-vice-versa-in-kub)

[3] [Load Balancing in Kubernetes: A Step-by-Step Guide](https://tamerlan.dev/load-balancing-in-kubernetes-a-step-by-step-guide/)

[4] [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

[5] [Gateway-api](https://gateway-api.sigs.k8s.io/)