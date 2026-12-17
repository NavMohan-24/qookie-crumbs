In the last blog, we discussed the different built-in workload resources in Kubernetes. Towards the end, we briefly introduced the concept of a `Service`. To make our application reliably discoverable by users or other applications, we expose it using the Service API. In this blog, we will delve into Services and look at their different types.

A Service object (created using the Service API) defines a set of logical endpoints and a policy for how to reach them. Usually, the **endpoints are pods** whose labels match the selector labels we specify while creating the Service. Information about these endpoints is stored in `EndpointSlice` objects. Kubernetes automatically creates one or more EndpointSlice objects for a Service that has selector labels. An EndpointSlice groups network endpoints by unique combinations of IP family, protocol, port number, and Service name. Kubernetes actively tracks changes in the endpoints (e.g. when a pod is replaced or becomes unready) and updates the EndpointSlice objects. Note that a Service can also be created without selector labels. In such cases, we have to create the EndpointSlice object manually and connect it to the appropriate Service.

The Service API also allows us to specify the type of Service we want. The accessibility needs of our application often determine the type we should choose. Depending on these needs, we can make an application accessible only within the cluster or from outside. Figure 1 shows the distinction between the different Service types. We discuss them briefly in the next section.

### Service types

<!-- ![service-types](../images/quantum-services-playground/service-types.svg) -->

<figure>
    <img src="./images/quantum-services-playground/service-types.svg"
         alt="service-types">
     <figcaption style="text-align: center; font-weight: bold;">
        Fig 1: Comparison between the different Service types in Kubernetes.
    </figcaption>
</figure>

If we create a Service without explicitly specifying a type, Kubernetes creates a `ClusterIP` Service. It is accessible only within the cluster. The ClusterIP is called a virtual IP because no actual server or network card listens on that address. Every node usually runs a Kubernetes component called `kube-proxy`. It watches the Services and EndpointSlices, and writes packet-forwarding rules into the node's kernel [1]. When a pod sends a request to the Service's IP and port, the kernel catches it. It then forwards the request to the IP address of a backend pod. Despite its name, kube-proxy does not sit in the path of the traffic. It only keeps the rules up to date.

To expose a Service to outside users or applications, the easiest and most direct approach is a `NodePort` Service. It is built on top of ClusterIP. The main difference is that it reserves a port (default range: 30000-32767) on each node for external communication. kube-proxy creates the required configuration to forward traffic received at `<NodeIP>:<NodePort>` to the appropriate endpoint [2]. However, NodePort Services are rarely used for complex, production-ready applications. This is mainly because of three limitations. The number of available ports is limited. One port must be reserved per Service. We also have to keep track of changes in node IP addresses.

The limitations of NodePort Services can be addressed, to a certain extent, by putting a load balancer in front of them. A load balancer is a networking device or software service. It sits between users and our application and distributes incoming traffic across multiple backends. To get one, we simply set the Service type to `LoadBalancer`. Kubernetes then asks the cloud provider to create an external load balancer for us (e.g. AWS Elastic Load Balancing, Google Cloud Load Balancing) and connects it to our Service. Since LoadBalancer Services are built on top of NodePort, the load balancer typically forwards traffic to the nodes. From there, it reaches the backend pods just like before.

An external load balancer is a good solution when dealing with a single Service. However, as the number of Services grows, we need one load balancer per Service. This approach does not scale, since we pay the cloud provider for each load balancer [3].

Moreover, the load balancers created for LoadBalancer Services usually work at Layer 4 (Transport layer). This type of routing is fast and has minimal overhead. The routing decisions are straightforward, as they only look at IP addresses and ports. However, if we need smarter routing decisions based on the contents of the request (headers, URL, cookies etc.), we require Layer 7 (Application layer) routing. Layer 7 routing is handled by `Ingress` [4] and its successor, the `Gateway API` [5]. Both can route requests based on details like the hostname, path, or headers. This lets a single entry point serve several Services behind one URL.

So far, while discussing Service types, we implicitly assumed our application to be stateless. Every Service type we discussed is built on ClusterIP, and kube-proxy routes incoming traffic to one of the healthy pods. This works for a stateless application (for instance, our transpiler service). However, our calibration-as-a-service example has one pod per device. We want to expose all the pods through a common Service. But we do not want requests to be routed to an arbitrary pod. Requests will be device-specific, so each one must reach the correct backend pod. For such cases, we use a special type of Service called a **Headless Service**.

A Headless Service is of ClusterIP type, but we set the ClusterIP to `None`. Thus, routing and packet forwarding are not implemented using a virtual IP or proxies. When combined with `StatefulSets`, each pod gets a unique DNS name (`<pod_name>.<svc_name>.<namespace>.svc.cluster.local`). For a normal Service, kube-proxy mediates the routing. For a Headless Service, the cluster DNS (e.g. CoreDNS) resolves names directly to pod IPs, and the client connects to the pod itself.

A Headless Service only lets each pod be reached by its own DNS name from inside the cluster. To expose the pods outside, something in front has to read each request (for example, the device ID) and send it to the right pod. This is exactly the Layer 7 routing we discussed earlier.

With this, we have taken a first look at Kubernetes from the application developer's side. We know how to run applications in pods, manage them with workload resources, and expose them using Services. But a question remains: how do we tell Kubernetes what we want? So far, we have only talked about our needs. Kubernetes usually expects them in a structured file called a manifest, which describes the desired state of our application. In the next blog, we will look at how to write one. After that, we will go beyond the developer's view and explore the architecture of a Kubernetes cluster, to see how it turns that desired state into reality.


**References**

[1] [Virtual IPs and Service Proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/#proxy-modes)


[2]  [Stack Overflow Discussion](https://stackoverflow.com/questions/65887993/when-to-choose-loadbalancer-over-nodeport-service-typeor-vice-versa-in-kub)

[3] [Load Balancing in Kubernetes: A Step-by-Step Guide](https://tamerlan.dev/load-balancing-in-kubernetes-a-step-by-step-guide/)

[4] [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

[5] [Gateway-api](https://gateway-api.sigs.k8s.io/)