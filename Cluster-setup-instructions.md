## 1. Local Development Environment (Hot-Reloading)

This document outlines the setup for a high-speed local development environment. The goal is to achieve **hot-reloading**, where changes made to the local Python source code are reflected instantly in the application running inside Kubernetes, bypassing the standard `git push` $\rightarrow$ CI/CD $\rightarrow$ Docker build $\rightarrow$ `kubectl apply` cycle.

### 1.1. What: The Goal

The primary objective is to create a development feedback loop that is measured in seconds, not minutes. This setup allows you-the developer-to run the application within a realistic Kubernetes (Minikube) environment while still using your local code editor, with changes automatically reloaded by the server inside the pod.

This environment is **completely isolated** from the `test` and `prod` environments. It uses a dedicated deployment and direct port-forwarding, ensuring your development work does not interfere with other environments sharing the same cluster.

### 1.2. Why: The Mechanism

This workflow functions by creating a "bridge" between your local filesystem and the container running inside the `minikube` pod. It relies on three core components:

1.  **`minikube mount`**: This command establishes a persistent connection between a directory on your host machine (your PC) and a directory inside the Minikube virtual machine's filesystem (the "node"). This makes your source code "visible" to the Kubernetes node.

2.  **`deployment-dev.yaml`**: This is a *dedicated* Kubernetes `Deployment` manifest. It differs from a standard `deployment.yaml` in crucial ways:

      * **`hostPath` Volume:** It instructs Kubernetes to mount the directory *from the Minikube VM* (e.g., `/data/my-project`), which `minikube mount` is synced to, directly into the container's filesystem at `/app`. This **shadows** (hides) the original code that was baked into the Docker image, replacing it with your live local code.
      * **Flask Debug Mode:** It overrides the container's `env` and `command` to force Flask into debug mode (`FLASK_DEBUG=1`). In this mode, Flask continuously monitors the filesystem for changes. When it detects a change in the mounted `/app` directory (your local file), it automatically restarts the server.
      * **Unique Label (`app: scalable-app-dev`):** This label ensures that the standard `Service` (like the `LoadBalancer` for `test` or `prod`) ignores this pod. This prevents test/prod traffic from being routed to your development instance.

3.  **`kubectl port-forward`**: This command creates a direct, private network tunnel from your local machine's `localhost:8080` to the specific `scalable-app-dev` pod's port `5000`. This bypasses all Kubernetes service discovery and networking (like `Service` or `Ingress`), giving you direct access to the debug pod.

### 1.3.How: Step-by-Step Workflow

Follow these steps to run the hot-reloading development environment.

#### 1.3.1. Key Components (The "What to Make")

Ensure you have a dedicated "dev" deployment manifest. Create this file at `k8s/dev/deployment-dev.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scalable-app-dev
  namespace: test # Deployed to the 'test' namespace
  labels:
    app: scalable-app-dev # <-- 1. Unique label
spec:
  replicas: 1
  selector:
    matchLabels:
      app: scalable-app-dev
  template:
    metadata:
      labels:
        app: scalable-app-dev # <-- 1. Must match selector
    spec:
      containers:
      - name: scalable-app
        # Use any existing build; it will be shadowed
        image: najsv98/scalable-app:build-12 
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 5000
        env:
        - name: FLASK_DEBUG # <-- 2. Enable hot-reload
          value: "1"
        command: ["flask", "run", "--host=0.0.0.0", "--port=5000"] # <-- 2. Run debug server
        volumeMounts:
        - name: dev-code
          mountPath: /app # <-- 3. Path to code *inside* the container
      volumes:
      - name: dev-code
        hostPath:
          path: /data/my-project # <-- 3. Path *inside* the Minikube VM
          type: Directory
```

#### 1.3.2. Start the File Sync (Terminal 1)

Open your first terminal. Run `minikube mount` to connect your local project directory to the `hostPath` specified in the YAML file.

**Note:** The target path (`/data/my-project`) **must** match `volumes.hostPath.path` in your `deployment-dev.yaml`.

```bash
# Example for Windows. Adjust your source path accordingly.
# This command must be left running.
minikube mount .:/data/my-project
```

#### 1.3.3. Run the Dev Pod & Port-Forward (Terminal 2)

Open a second terminal to manage the Kubernetes resources.

1.  **Apply the `dev` deployment:**

    ```bash
    kubectl apply -f k8s/dev/deployment-dev.yaml
    ```

2.  **Start the port-forward:**
    This command connects your local `8080` to the pod's `5000`.

    ```bash
    # This command must also be left running.
    kubectl port-forward deployment/scalable-app-dev 8080:5000 -n test
    ```

#### 1.3.4. Develop

You are now set up:

  * Access your application at **`http://localhost:8080`**.
  * Open your project (e.g., `C:\..._local\distributed-systems-project`) in your code editor.
  * Modify any `.py` file and save it.
  * The Flask server in the pod (streaming logs in Terminal 2, if `port-forward` is verbose) will detect the change and restart.
  * Refresh your browser. Your code changes will be live.


## 2. Multi-Environment Deployment (Test & Prod)

This project doesn't just run one application; it simulates a multi-environment (Test and Production) setup within the single Minikube cluster. This allows us to validate changes in a 'test' environment before "promoting" a new image to 'prod', all on a local machine.

The `dev` environment (Chapter 7) is for hot-reloading. The `test` and `prod` environments are for simulating a real-world deployment pipeline.

### 2.1. Architecture: Isolated Resources, Shared Entrypoint

The setup relies on **resource isolation** and a **shared ingress controller**:

1.  **Isolated Resources:** Each environment (`test` and `prod`) has its own dedicated set of Kubernetes manifests:

      * `deployment.yaml`
      * `service.yaml`
      * `ingress.yaml` 

    This ensures the `prod` pods are separate from the `test` pods, allowing them to run different image versions (e.g., `scalable-app:build-12` for test, `scalable-app:build-20` for prod).

2.  **Shared Ingress Controller:** We use the **single** NGINX Ingress controller (from `minikube addons enable ingress`) as the one and only "front door" for the entire cluster.

3.  **Host-Based Routing:** The controller uses **host-based routing** to differentiate traffic. It inspects the `Host` header of every incoming request:

      * A request for `http://test.scalable-app.local` is routed to the `test` Service.
      * A request for `http://prod.scalable-app.local` is routed to the `prod` Service.

### 2.2. Production Manifests (What was done)

To create the `prod` environment, we duplicated the `test` manifests and modified their `name` and `host` fields. These files should be placed in a structure like `k8s/prod/`.

### 2.3. Setup for a New Developer

Here is the complete workflow to get *both* the `test` and `prod` environments running.

1.  **Start Minikube:**

    ```bash
    minikube start
    ```

2.  **Enable Ingress Addon:**

    ```bash
    minikube addons enable ingress
    ```

3.  **Patch Controller Service (One-Time Setup):**
    For `minikube tunnel` to work correctly on Windows, the controller's service must be `type: LoadBalancer`. Run this command once:

    ```powershell
    kubectl patch svc ingress-nginx-controller -n ingress-nginx --% -p '{"spec": {"type": "LoadBalancer"}}'
    ```

4.  **Run the Tunnel (Terminal 1):**
    Open a **new, dedicated terminal** and run this. It must be left running to maintain the network connection.

    ```bash
    minikube tunnel
    ```

5.  **Configure Hosts File:**
    Edit your `C:\Windows\System32\drivers\etc\hosts` file as an **Administrator**. Add entries pointing *both* hostnames to `127.0.0.1` (which is the `EXTERNAL-IP` assigned by the tunnel on Windows).

    ```
    127.0.0.1 test.scalable-app.local
    127.0.0.1 prod.scalable-app.local
    ```

    (You may need to run `ipconfig /flushdns` after saving).

6.  **Deploy All Applications (Terminal 2):**
    In your original terminal, apply the manifests for *both* environments.

    ```bash
    kubectl apply -f k8s/test/
    kubectl apply -f k8s/prod/
    ```

### 2.4. Verification

You can now access both environments from your browser:

  * **Test:** `http://test.scalable-app.local` (Routes to `test` pods)
  * **Prod:** `http://prod.scalable-app.local` (Routes to `prod` pods)

To promote a change, you would build a new image and update the `prod` deployment. To do it you need to change the `build-16` with the version of your image:

```powershell
kubectl set image deployment/scalable-app scalable-app=najsv98/scalable-app:build-16 -n prod
```
