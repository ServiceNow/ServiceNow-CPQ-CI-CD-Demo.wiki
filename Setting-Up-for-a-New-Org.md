## Setting up the CI/CD Workflow for the first time

While the directions below aim to make the setup as easy as possible, you should have a basic understanding of Git.

### 1. Create a New Private GitHub Repository

Where the repo is created and who has access to it is up to you.

### 2. Add GitHub Actions Workflow

In your repository, create the following directory:

```bash
.github/workflows
```

This is where you will place your `.yaml` files containing the GitHub Action workflows. 

You can do this by:
- Adding a file directly in the GitHub UI after repo creation 
- Pushing from your local environment using Git.

---

## Permissions

> 📝 **The next steps are very important; the workflow will fail if these are not configured correctly.**

### Add Secrets and Variables

Go to your repository’s settings:

```
Settings > Secrets and variables > Actions
```

Add the following:

#### Secrets

- `LOGIK_SANDBOX_API_KEY`
- `LOGIK_STAGING_API_KEY`
- `LOGIK_MAIN_API_KEY`

#### Variables

- `LOGIK_SANDBOX_API_URL`
- `LOGIK_STAGING_API_URL `
- `LOGIK_MAIN_API_URL`
- `GIT_USER`
- `GIT_EMAIL`

> 📝 The Git user and email must match your GitHub username and the email associated with your GitHub account as that will be the person Git uses to make the commits.

### Example Configuration
```env
LOGIK_SANDBOX_API_KEY = DY3sVWiKKpIrPmw5aTk1m_JJpQeMtkl8zr
LOGIK_STAGING_API_KEY = VY2sVWiKYpIrWmw4bHk3m_RJpGeitkz8zr
LOGIK_MAIN_API_KEY = ZY9sVWiKOpIrImw6aTk9m_XJpGeMtkz8zx

LOGIK_SANDBOX_API_URL = https://ci-cd-sandbox.demo01.logik.io/
LOGIK_STAGING_API_URL = https://ci-cd-staging.demo01.logik.io/
LOGIK_MAIN_API_URL = https://ci-cd-main.demo01.logik.io/

GIT_USER = cblogik
GIT_EMAIL = cbanas@logik.io
```

### Ensure Workflow Permissions

Follow these steps to ensure your GitHub Actions workflow has the correct permissions:

### 1. Navigate to Repository Settings

Go to your GitHub repository and open:

```
Settings > Actions > General
```

### 2. Set Workflow Permissions

In the **"Workflow permissions"** section:

- Select **"Read and write permissions"**
- Check the box for **"Allow GitHub Actions to create and approve pull requests"**

![image](https://github.com/user-attachments/assets/45bd13f4-3c30-4ebb-8343-e8686c7ec4fd)

> 📝 **Note:** If you're creating this repository inside `CloudAcceleratorLabs`, you may not be able to check the pull request approval box. This will **not** affect the action's functionality.

---

## Controlling When the Workflow Runs

By default, the workflow is scheduled to run every hour using a cron job.  
If you don’t want the job to run on a schedule, or if you want to change the interval, you can modify the `cron` expression.

> 📝 **Note:** The fastest GitHub allows a workflow to run is every **5 minutes**.  
> Refer to https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule for more details.

### Example: Run Every Hour
```yaml
on:
  schedule:
    - cron: '0 * * * *'  # Runs every hour on the hour
```

### Example: Run Manually (on Dispatch)

If you prefer to trigger the workflow manually instead of on a schedule, use the `workflow_dispatch` trigger:

```yaml
on:
  workflow_dispatch:
```

### How to Manually Trigger the Workflow

1. Go to the **Actions** tab in your GitHub repository.
2. Select the `Logik - Pull All Blueprints, Fields, and Rules, Commit to Sandbox, and Deploy to Staging and Main` workflow.
3. Click the **Run workflow** button.

From there, the workflow will dispatch and begin running.

While the action is running:
![image](https://github.com/user-attachments/assets/2329aa21-7241-48de-8a44-c1c0a23d5086)

When the action successfully completes:
![image](https://github.com/user-attachments/assets/408a8e9a-4d48-41ad-8fd8-36d18405de80)
