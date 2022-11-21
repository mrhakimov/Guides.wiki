<img width="611" alt="image" src="https://user-images.githubusercontent.com/29480849/202926033-8c875934-e655-45f4-bb98-a937d14afaa6.png">

### The need for container orchestration tool
<img width="664" alt="image" src="https://user-images.githubusercontent.com/29480849/202939213-b1e1d89f-bb2a-4255-9e15-521d1107cb9e.png">

### The features of the orchestration tool
<img width="615" alt="image" src="https://user-images.githubusercontent.com/29480849/202939578-2b120fec-3a31-4315-9c66-8bc1278a5c48.png">

### Pod
* an abstraction on top of containers (meaning not only Docker can be used here)
<img width="823" alt="image" src="https://user-images.githubusercontent.com/29480849/202940163-4548862d-b56d-40a2-a112-6566ec4bf381.png">

### Service
* communication
* solves problem of IP-address re-creation
* services may be external (for the app) and internal (for db, not accessible from the outside)
<img width="432" alt="image" src="https://user-images.githubusercontent.com/29480849/202940284-d75e3685-754e-4546-9d45-2fa5e3b6cdc4.png">

* service has 2 functions: **permanent IP** and **load balancing**

### Ingress
* traffic routing
* allows to have normal domain with secure protocol (https) instead of IP-address and http
<img width="328" alt="image" src="https://user-images.githubusercontent.com/29480849/202940860-ebedc2f7-1198-49fd-ab4c-ad7b1fd9d04b.png">

### ConfigMap & Secrets
The problem
* need to rebuild
* ConfigMap is used as an external config file
* Secrets is used for storing credentials like password (it's base64-encoded, but encoding isn't enabled by default)
* Secrets and ConfigMap can be used as an environment variables or properties file inside the pod
<img width="414" alt="image" src="https://user-images.githubusercontent.com/29480849/202941583-4da7f76b-b4a3-4a2b-96c9-0fa9bab895a5.png">
<img width="508" alt="image" src="https://user-images.githubusercontent.com/29480849/202942728-c750f2c6-a798-4339-a356-3296d7579ee0.png">

### Volumes
<img width="733" alt="image" src="https://user-images.githubusercontent.com/29480849/202942925-d95d1a92-2c23-473c-b621-392b77f901be.png">

* k8s doesn't manage persistance (proper hard drive, replication, and back-ups are **your** problems)

### Deployment
* allows to create a "template" for a pod and set the number of replicas
<img width="324" alt="image" src="https://user-images.githubusercontent.com/29480849/202943290-48c0dc18-eab2-4638-ac16-97a9145f464b.png">

### StatefulSet
* can set the number of replicas but also takes care of synchronization
* configuring StatefulSet is **hard**, so usually this is done not in k8s
<img width="252" alt="image" src="https://user-images.githubusercontent.com/29480849/202943656-ae595458-cd1e-4f94-bac0-3d2874cfb0f0.png">

## Architecture of k8s
* each Node has 3 processes
* **kubelet** - interacts with both container runtime and the node, starts the pod with a container inside
<img width="528" alt="image" src="https://user-images.githubusercontent.com/29480849/202944301-03b62736-5cd3-4047-bbe1-9ac5723198ba.png">

### How to interact with the cluster?
<img width="394" alt="image" src="https://user-images.githubusercontent.com/29480849/202944544-da67e430-ff50-4867-b1cb-0efb0eed2e7b.png">
