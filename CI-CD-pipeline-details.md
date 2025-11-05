## 1. What is a CI/CD Pipeline?

**CI/CD** stands for **Continuous Integration** and **Continuous Deployment** (or Delivery). It is the backbone of modern software development, automating the process of building, testing, and releasing code.

  * **Continuous Integration (CI):** This is a practice where developers frequently merge their code changes into a central repository (like our `main` branch). A CI service (like GitHub Actions) automatically runs a pipeline that **builds** the code, runs **tests** (like unit tests), and **scans** it for vulnerabilities. The goal is to catch bugs and integration issues early.
  * **Continuous Deployment (CD):** This is the next step. After CI successfully validates the code, CD automatically **deploys** the application to an environment. In our case, this is fully automated for the `test` environment.

**Why do we use it?**

  * **Speed:** Automates the release process, allowing us to deploy new features and bug fixes quickly.
  * **Reliability:** Removes manual, error-prone steps. Every deployment follows the exact same, proven process.
  * **Quality:** Ensures that every change is automatically tested before it's released, improving code quality.

## 2. Our Pipeline Philosophy

Our CI/CD pipeline is designed to be both automated for speed (in the `test` environment) and deliberate for stability (in the `prod` environment).

It is split into two distinct mechanisms:

1.  **Continuous Integration (CI):** Managed by **GitHub Actions**, this process builds and publishes the application image.
2.  **Continuous Deployment (CD):** This is handled differently for `test` (automatic) and `prod` (manual).

## 3. `test` Environment (Automatic Deployment)

The deployment to `test` is a two-part process that fully automates the cycle from `git push` to a live deployment.

### Component 1: CI (GitHub Actions) - The "Build"

This process is defined in `.github/workflows/python-tests.yml`.

**Trigger:** A `git push` to the `main` branch.

**Stages:**

1.  **`test` Job:**
      * Checks out the code.
      * Sets up Python 3.8.
      * Installs dependencies (`pip install -r requirements.txt`).
      * Runs unit tests (`pytest`).
2.  **`build-and-deploy` Job:**
      * Only runs if the `test` job succeeds (`needs: test`).
      * Logs into Docker Hub using `DOCKER_USERNAME` and `DOCKER_PASSWORD` secrets.
      * Builds the Docker image.
      * Pushes the image to Docker Hub with **two tags**:
          * `${{ secrets.DOCKER_USERNAME }}/scalable-app:latest`
          * `${{ secrets.DOCKER_USERNAME }}/scalable-app:build-${{ github.run_number }}` (e.g., `najsv98/scalable-app:build-42`)

> **Key Point:** This GitHub Action workflow **does not deploy anything**. Its sole responsibility is to **test** the code and **publish** a new versioned image to Docker Hub. The `kubectl` setup in the file is not used for a deployment.

### Component 2: CD (Image Watcher) - The "Deploy"

This process is defined in `k8s/test/watcher.yaml`. We use a "pull" model (similar to GitOps) where the cluster itself polls for updates.

**Mechanism:**

1.  **Resource:** A Kubernetes `CronJob` named `image-watcher` is deployed in the `test` namespace.
2.  **Frequency:** It runs **every minute** (defined by `schedule: "* * * * *"`).
3.  **Logic (the `watch.sh` script):**
      * **Check Docker Hub:** The script queries the Docker Hub API to find the latest tag matching the `build-XXX` format (e.g., `build-42`) for the `najsv98/scalable-app` repository.
      * **Check Local:** It reads the *currently deployed* tag by inspecting the `imageVersion` annotation on the `scalable-app` `Deployment` in the `test` namespace.
      * **Compare:** It numerically compares the two versions (e.g., "is remote `42` greater than local `41`?").
      * **Update:** If a newer version is found:
        1.  It executes `kubectl set image deployment/scalable-app ...` to apply the new image (e.g., `najsv98/scalable-app:build-42`).
        2.  It updates the `imageVersion` annotation on the `Deployment` with the new number (e.g., `imageVersion: "build-42"`) for the next check.

This `CronJob` has the necessary RBAC permissions (via a `Role` and `RoleBinding`) to `get`, `list`, and `patch` deployments, but only within the `test` namespace.

## 4. `prod` Environment (Manual Promotion)

As you noted, deployment to production is **not** automatic. It is a **manual promotion** to ensure stability.

The process is as follows:

1.  **CI (Build):** A `git push` on `main` has triggered the pipeline, which built and tested the image (e.g., `najsv98/scalable-app:build-42`).
2.  **CD (Test):** The `build-42` image has been automatically deployed to the `test` environment (accessible at `http://test.scalable-app.local`) by the `watcher`.
3.  **Validation:** The team manually validates the application's functionality on the `test` environment.
4.  **Promotion (Manual):** Once the image is validated, an operator promotes that exact version to production by running the command you provided.

**Manual Promotion Command example:** Promote the validated "build-42" to production (Assuming the prod deployment is in the 'prod' namespace)

```bash
kubectl set image deployment/scalable-app-prod scalable-app=najsv98/scalable-app:build-42 -n prod
```