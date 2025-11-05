## 1.Development Philosophy 

Our project uses a "Git-centric" workflow. This means:

  * **You WILL NOT run Kubernetes** (`minikube`, `kubectl`, `helm`) on your local machine.
  * **You WILL use Docker Compose** to run lightweight, local-only instances of MongoDB and Redis.
  * **All deployments** to our `dev`, `test`, and `prod` clusters are handled automatically by **CI/CD (GitHub Actions)** when you open and merge Pull Requests.

Your job is to write great code, run tests locally, and push to GitHub. The pipeline handles the rest.

## 2. Prerequisites

Before you begin, please ensure you have the following tools installed and working on your system.

  * **Git**
      * **Purpose:** For cloning the repository and managing your code.
      * **Install Guide:** [git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
  * **Python 3.10+**
      * **Purpose:** The runtime for our Flask application.
      * **Recommendation:** We strongly recommend using [pyenv](https://github.com/pyenv/pyenv) to manage your Python versions.
  * **Poetry**
      * **Purpose:** Our dependency manager. It handles the virtual environment and package installation.
      * **Install Guide:** [python-poetry.org/docs/\#installation](https://www.google.com/search?q=https://python-poetry.org/docs/%23installation)
  * **Docker & Docker Compose**
      * **Purpose:** Used to run our local database (MongoDB) and cache (Redis).
      * **Install Guide:** [docs.docker.com/desktop/](https://docs.docker.com/desktop/) (Docker Desktop includes Docker Compose).

## 3\. Local Environment Setup

Follow these steps to get the application running on your machine.

### Step 1: Clone the Repository

```bash
# Clone the project to your local machine
git clone https://github.com/naj-S-V/distributed-systems-project.git

# Navigate into the project directory
cd distributed-systems-project
```

### Step 2: Install Dependencies

Poetry will create a virtual environment (`.venv`) in the project folder and install all required Python packages.

```bash
# This reads the poetry.lock file and installs everything
poetry install
```

### Step 3: Configure Environment Variables

We use a `.env` file to store local configuration (like database passwords), which is ignored by Git.

```bash
# Copy the example file to create your local .env file
cp .env.example .env
```

> **Note:** The default values in `.env.example` are already configured to connect to the Docker Compose services you're about to start. You shouldn't need to change anything.

### Step 4: Start Local Backing Services

This command will start MongoDB and Redis in the background.

```bash
# Start the services in detached mode
docker-compose up -d
```

You can check that they are running with `docker-compose ps`.

### Step 5: Run the Flask Application

Now you're ready to start the app\!

```bash
# 'poetry run' executes the command inside the virtual environment
# The --debug flag enables hot-reloading
poetry run flask run --debug
```

Your application is now running\! You can access it at **`http://localhost:5000`**. Any changes you make to the Python code will automatically restart the server.

## 4\. How to Run Tests

Before pushing your code, you must run the test suite. Our tests also connect to the local Docker Compose services.

```bash
# This will discover and run all tests in the 'tests/' directory
poetry run pytest
```

## 5\. Contribution Workflow (CI/CD)

Here is the day-to-day process for adding a new feature.

### Step 1: Create a Feature Branch

Always start new work from an up-to-date `main` branch.

```bash
# Get the latest code
git checkout main
git pull origin main

# Create your new branch
git checkout -b feature/my-new-feature
```

### Step 2: Code and Test

1.  Make your code changes. Your local server (`flask run --debug`) will hot-reload so you can test manually in your browser.
2.  Add or update tests in the `tests/` directory.
3.  Run the tests locally to confirm everything passes:
    ```bash
    poetry run pytest
    ```

### Step 3: Push and Open a Pull Request (PR)

Once your feature is complete and tests are passing, push your branch to GitHub.

```bash
# Push your branch to the remote repository
git push origin feature/my-new-feature
```

After pushing, go to the GitHub repository page. You will see a prompt to **"Open a Pull Request"** for your new branch. Please target the `main` branch.

### Step 4: CI Pipeline & Code Review

When you open a PR, our GitHub Actions pipeline will automatically:

1.  **Run Linters & Tests:** Ensure code quality and that all tests pass in a clean environment.
2.  **(Optional) Deploy a Preview:** It may build a Docker image of your branch and deploy it to our `dev` cluster. A link will be posted as a comment in your PR.

A teammate will review your code. Once your PR is approved and all checks are green, it will be merged.

### Step 5: Merging

Merging your PR into `main` automatically triggers our **CD (Continuous Deployment)** pipeline, which will deploy your changes to the `test` and/or `prod` environments.