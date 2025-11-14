## Interpreting the GitHub Action UI

Understanding the GitHub Actions interface is key to monitoring and troubleshooting your Logik workflow.

---

### ServiceNow CPQ Action Badge

The `Logik` action badge is the one that triggers the CI/CD workflow:

![Logik Action Badge](https://github.com/user-attachments/assets/1bda6296-89ef-442f-bdb4-f87ce2c7c9c7)

---

### In-Progress Indicator

When the workflow is running, a **yellow spinning orb** appears. This typically lasts around 3 minutes while the steps are executed.
![In-Progress Workflow](https://github.com/user-attachments/assets/95f3e0ef-7c26-4883-aa0c-611ca189eac6)

When the workflow completes successfully, you'll see a green checkmark:
![Successful Workflow](https://github.com/user-attachments/assets/b992ba8d-d19e-4614-932c-b8d082902a6d)

If the workflow encounters an error, a red ❌ icon will appear:
![image](https://github.com/user-attachments/assets/1026b608-33ba-428f-b79a-7cc53cd3101f)

---

### Viewing Step-by-Step Logs


To inspect the logs for each step:

1. Click on the **“Logik”** workflow run.
2. Expand individual steps such as:
- `Fetch Blueprints`
- `Convert CSV→YAML`
- `Commit Changes`

This will show real-time logs for each stage of the workflow.
![Expanded Logs](https://github.com/user-attachments/assets/98309674-4150-4a65-818d-60c6f6834a0f)

> **Example of expanded logs:**
![Screenshot 2025-06-17 at 11 40 50 AM](https://github.com/user-attachments/assets/99a3a12a-577e-41a1-8532-e7e1b9f5d1d6)
