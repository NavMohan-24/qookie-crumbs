In the last blog, we saw how Services make our application reachable, inside and outside the cluster. But a question remained: how do we tell Kubernetes what we want in the first place? We do this with a manifest. A manifest is a structured file that describes the desired state of our application. We only declare what we want. Kubernetes then works out how to get there. This process is called reconciliation. In this blog, we will look at how to write a manifest.

A manifest is commonly written in JSON or YAML format. It is built around four top-level fields: `apiVersion`, `kind`, `metadata` and `spec` (or `data` for some types of resources). Each top-level field has several sub-fields. We can explore them by running the following `kubectl` command.

```sh
kubectl explain <kind>.<field>
```



As an example, Fig 1 and Fig 2 show a pod manifest and a deployment manifest for the transpiler of our example application.

<div class="code-row">
<figure>

```yaml
# transpiler pod 
apiVersion: v1
kind: Pod
metadata:
  name: transpiler
  namespace: default
  labels:
    app: transpiler-app
    tier: backend 
spec:
  containers:
    - name: transpiler-container
      image: transpiler-image:v1
      ports:
        - containerPort: 8080
          protocol: TCP
      env:
        - name: ENVIRONMENT
          value: "production"

        - name: IBM_API_KEY
          valueFrom: 
            secretKeyRef:
              name: transpiler-secret
              key: api-key
      resources:
        requests:
          # minimum required resources
          cpu: "1000m"
          memory: "64Mi"
        limits:
          # maximum allowed resources
          cpu: "4000m"  
          memory: "128Mi"
  restartPolicy: Always
```
<figcaption> Fig 1: Pod Manifest</figcaption>
</figure>
<figure>

  ```yaml
# transpiler deployment 
apiVersion: apps/v1
kind: Deployment
metadata:
    name: transpiler
    namespace: default
    labels:
        app: transpiler-app
        tier: backend     
spec:
    replicas: 2
    selector:
      matchLabels:
        app: transpiler-app
    template:
      metadata:
        labels:
          app: transpiler
      spec:
        containers:
          - name: transpiler-container
            image: transpiler-image:v1
            ports:
              - containerPort: 8080
                protocol: TCP
            env:
              - name: ENVIRONMENT
                value: "production"

              - name: IBM_API_KEY
                valueFrom: 
                  secretKeyRef:
                    name: transpiler-secret
                    key: api-key
            resources:
              requests:
                # minimum required resources  
                cpu: "1000m" 
                memory: "64Mi"
              limits:
                # maximum allowed resources
                cpu: "4000m"  
                memory: "128Mi"
```
<figcaption>Fig 2: Deployment Manifest</figcaption>
</figure>
</div>

The `apiVersion` is written as `<api-group>/<version>`. The API group is a logical grouping of resources. Legacy resources like `Pod` and `Service` belong to the core group. For these, we omit the group from the `apiVersion`. Other resources have their own group. For instance, `apps` is used for Deployments and StatefulSets, and `networking.k8s.io` for Ingress. The version denotes the maturity of the resource. Versions like `v1` or `v2` denote mature and stable features. A beta version denotes a well-tested feature that may still change slightly. An alpha version denotes an experimental feature.

<div class="code-row">
<figure>

```yaml
# Service of ClusterIP type
apiVersion: v1
kind: Service
metadata:
  name: transpiler-service
spec:
  type: ClusterIP
  selector:
    app: transpiler-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```
<figcaption> Fig 3: Service Manifest (ClusterIP).</figcaption>
</figure>
<figure>

  ```yaml
# Service of LoadBalancer type
apiVersion: v1
kind: Service
metadata:
  name: transpiler-service-public
  annotations:
    # Configure the behaviour AWS Network Load Balancer (NLB) 
    service.beta.kubernetes.io/aws-load-balancer-type: "external"
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
spec:
  type: LoadBalancer
  selector:
    app: transpiler-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```
<figcaption>Fig 4: Service Manifest (LoadBalancer).</figcaption>
</figure>
</div>

We set the type of resource we want to create using the `kind` field. All the metadata about the resource goes into the `metadata` field. It includes the `name`, `namespace`, `labels` and `annotations` fields. The namespace defines a virtual cluster, or scope, where the resource lives. Labels are human-readable key-value pairs. We use them to organise, group and select a subset of resources. Services use labels to identify pods and send traffic to them. In the ClusterIP manifest (Fig 3), we define a service named `transpiler-service`. Its selector is set to the label `app: transpiler-app`. This allows the service to route traffic to the transpiler pod we defined in Fig 1.

The LoadBalancer service (Fig 4) has a few extra annotations compared to the ClusterIP service (Fig 3). Annotations are key-value pairs, similar to labels. However, we do not use them to identify resources. Kubernetes controllers, cloud providers and humans use them to configure behaviour, track provenance and trigger automation. In Fig 4, the annotations configure the behaviour of the AWS Network Load Balancer (NLB) that gets provisioned.

We use the `spec` field to declare the desired state of the resource. There is no single fixed list of fields for `spec`. It changes completely depending on the kind of resource. For a pod, we define the list of containers inside it. In the pod manifest (Fig 1), the transpiler pod has one container named `transpiler-container`. It uses the image `transpiler-image:v1`. We also specify the port the container listens on, and the CPU and memory it requires. In Fig 1, the container listens on port 8080. It requires at least one CPU core and 64 mebibytes of memory to run. We can also impose limits on the maximum resources it can consume.

<div class="code-row">
<figure>

```yaml
# Secret Manifest
apiVersion: v1
kind: Secret
metadata:
  name: transpiler-secret
  namespace: default
  labels:
    app: transpiler
    tier: backend
type: Opaque
data:
  # base-64 encoded api-key
  api-key: HEF----x 

```
<figcaption> Fig 5: Secret Manifest.</figcaption>
</figure>
<figure>

  ```yaml
# ConfigMap Manifest
apiVersion: v1
kind: ConfigMap
metadata:
  name: transpiler-config
  namespace: default
  labels:
    app: transpiler
    tier: backend
data:
  # environment variable
  ENVIRONMENT: "production"
  # flushes the print() immediately
  PYTHONUNBUFFERED: "1"

```
<figcaption>Fig 6: ConfigMap Manifest.</figcaption>
</figure>
</div>

Another important container field is `env`. It decouples the environment variables our application needs from the container image. The pod manifest in Fig 1 shows two ways of setting them. For `ENVIRONMENT`, we hardcode the value. For `IBM_API_KEY`, we populate the value dynamically from a Secret [1]. A Secret is a Kubernetes resource that stores confidential data. Fig 5 shows how to define one. The transpiler pod references the secret `transpiler-secret`. The `IBM_API_KEY` variable is then set during pod creation.

Secrets are often preferred over exposing confidential data directly in the application manifest. They make rotating credentials convenient, as we can update them independently of the application deployment. One thing to highlight is that rotating a secret often requires restarting the application pods. The pods need a restart to pick up the new environment variables.

For non-confidential data, we can use a ConfigMap [2] instead of hardcoding values. A ConfigMap is similar to a Secret (Fig 6).

Workload resources like `Deployment` share a similar manifest structure. However, a deployment must specify the number of replicas and the selector labels. The number of replicas gives the number of redundant pods the deployment manages. The deployment uses the selector labels under `matchLabels` to identify its pods. These must match the labels we give to the individual pods. The configuration of the individual pods is defined under the `template` field. There, `metadata` holds the labels and `spec` holds the container configuration. In the deployment manifest (Fig 2), the container configuration is identical to the pod manifest (Fig 1).

Other workload resources, like `StatefulSets`, belong to the same API group and have a similar manifest structure. However, it is customary to pair a StatefulSet with a headless service, for the reasons we discussed in the previous blog. Thus, the `spec` of the StatefulSet must mention the service name. We define a headless service like a normal service (Fig 3), but we set `clusterIP` to `None`. As in the deployment manifest (Fig 2), we must also define the selector labels in the service spec.

One resource we have not discussed yet is the `PersistentVolume` [3]. A Persistent Volume (PV) is a core resource. It represents physical or cloud storage provisioned in the cluster. PVs are cluster-scoped. An application accesses them through PersistentVolumeClaims (PVCs). A PVC spec has three important fields: `storageClassName`, `accessModes` and `resources`. The storage class name acts like a label that binds a PVC to a PV. Through access modes [4], we declare how the volume may be mounted across nodes or pods during binding and scheduling. The `resources` field gives the requested storage size. It must be less than or equal to the total storage available in the PV. A PVC binds to a PV when the storage class name, requested size and access modes match.

Persistent Volumes can be provisioned statically or dynamically. In static provisioning, the cluster admin creates the PVs beforehand, each with a defined storage class name. The PVCs then request the same storage class name. In dynamic provisioning, the storage is provisioned when a PVC is created. For this to work, the admin must define Storage Classes [5] with well-defined names. The PVCs must then refer to the name of an existing storage class in their manifest.

In this blog, we looked at how to write a Kubernetes manifest. Managing manifests is easy when we have a single application in a single environment. In practice, an application rarely stays in one. Instead, we run several environments. Each one is a separate copy of the application that serves a specific purpose. Usually, we try out changes in a development or test environment. A staging environment mimics production, so we can check a release before real users see it. The production environment is the one real users depend on. These copies differ in small ways, such as the image tag, replica count and resource limits. Even the **ENVIRONMENT** variable in Fig 1 should not say "production" everywhere. Copying and editing YAML files for each environment is error-prone.

Helm charts address this problem [6]. A chart packages related manifests as templates. We fill in the environment-specific values from a separate values file [7]. Helm also tracks each installed release, so we can upgrade or roll back an application as one unit [8]. Even so, a chart only generates manifests like those in Fig 1 to Fig 6. Understanding the manifest comes first.

<!-- In the next blog, we will briefly look at the Kubernetes architecture. It processes these manifests and works towards realising the desired state. -->


**References**


[1] [Secrets Documentation](https://kubernetes.io/docs/concepts/configuration/secret/)

[2] [ConfigMaps Documentation](https://kubernetes.io/docs/concepts/configuration/configmap/)

[3] [Persistent Volume](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) 

[4] [Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)

[5] [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)

[6] [Helm Charts](https://helm.sh/docs/topics/charts/)

[7] [Chart Template Guide](https://helm.sh/docs/chart_template_guide/)

[8] [Using Helm (releases, upgrades and rollbacks)](https://helm.sh/docs/intro/using_helm/)
