## First-Time Run Behavior
- All blueprints will be new, so every .yaml file is an “addition.”
- Git diff will show every file as added (green).
- Subsequent runs will only expose actual changes as diffs.

## Blueprint, Field, & Rule Export & Git Tracking Overview

This workflow retrieves all blueprints, Fields, Field Options, and Rules via the API, converts associated CSV files to YAML (for improved Git diffs), and commits them to version control.

**Note:**

All Blueprints are tracked in their own directory inside the "Blueprints" directory, and the original zip file from the Logik export is saved.
- Fields and Rules are managed in their own dedicated directories and accessed via separate API calls. 
- Despite only committing blueprints, the export process also fetches every field and rule in the org, including those not tied to any blueprint.

APIs used:

- [Get List of Blueprints](https://api-docs.logik.io/#logik-io-admin-api-blueprints-blueprint)
- [Export Blueprints](https://api-docs.logik.io/#logik-io-admin-api-blueprints-blueprint-export)
- [Get List of Fields](https://api-docs.logik.io/#get-list-of-fields)
- [Get a Field](https://api-docs.logik.io/#get-a-field)
- [Get Field Option](https://api-docs.logik.io/#get-picklist-field-options)
- [Get List of Rules](https://api-docs.logik.io/#get-list-of-rules)
- [Get a Rule](https://api-docs.logik.io/#get-a-rule)

## Adjusting How Many Fields, Rules, and Blueprints Are Retrieved

ServiceNow CPQ truncates all GET "All" API responses to 10 unless the size parameter is passed in. This will cause problems with the workflow as it will not receive the entire state of the ServiceNow CPQ org, so a large size parameter must be passed in to ensure it captures everything in one response. In the example below, the `curl` request includes a query parameter that controls how many blueprints are retrieved from the ServiceNow CPQ org.

```bash
"${{ vars.LOGIK_SOURCE_URL }}api/admin/v2/blueprints?size=1000&sort=modified,DESC"
```

### What It Does

- The `size=1000` parameter sets the maximum number of blueprints to retrieve.
- This value is currently set to `1000`
- The `sort=modified,DESC` ensures the most recently modified blueprints are retrieved first.

### How to Modify

If you need to change the number of blueprints retrieved (e.g., for testing or performance tuning), you can adjust the `size` parameter directly in the URL:

```bash
?size=500   # Retrieves up to 500 blueprints
?size=2000  # Retrieves up to 2000 blueprints
```

> **Note:** Increasing this value beyond 100,000 may lead to performance issues or API timeouts depending on your org's size and API limits.

## Blueprint Import & Deployment Workflow

This workflow uses the ServiceNow CPQ Admin APIs to import and deploy blueprints in a controlled sequence:

1. Import the Blueprint via the Matrix Loader API
* The workflow first calls the [Import File](https://api-docs.logik.io/#import-file) API to upload the blueprint ZIP file to your ServiceNow CPQ org using the Matrix Loader. This step initiates the import job on the server.

2. Monitor the Import Job Status
* After triggering the import, the workflow polls the [Get Admin Job Status API](https://api-docs.logik.io/#get-admin-job-status) to ensure the import completes successfully before proceeding. This ensures the system does not attempt to deploy a blueprint before it has been fully imported.

3. Deploy the Blueprint
* Once the import job is confirmed as complete, the workflow calls the [Deploy a Blueprint](https://api-docs.logik.io/#deploy-a-blueprint) API to push the blueprint live in the target environment. This final step activates the blueprint and makes it available for use.

> **Best Practice:** Always wait for the import job to complete before deploying to avoid partial or failed deployments.

A similar flow is used in the export of blueprints, where the job ID is checked via API before continuing on to the next blueprint export if there are multiple blueprints to export.

## Step-by-Step Execution

#### High-level flowchart of how the git action works:
![image](https://github.com/user-attachments/assets/781eefef-5ab4-4fc9-9b6f-0b9572db007d)

At the start of the git action, a new Sandbox branch is created by checking out the Main branch. So, at this point in time, the most recent Sandbox, Staging, and Main branches are all the same. From there, all blueprint fields and rules will be fetched from the Sandbox (Dev) org and committed to the current Sandbox branch inside their own git actions.

These can be viewed in their own commit history
![Screenshot 2025-06-12 at 1 53 15 PM](https://github.com/user-attachments/assets/54a9b2c4-994c-4cbd-9abb-30465d9acd20)

The sequence of the git actions workflow
![image](https://github.com/user-attachments/assets/68f21ba2-2f3a-4e0e-9bb7-e055cd0dd54f)

As imports into ServiceNow CPQ do not remove or account for items that do not exist, the Staging (Test) and Main (Prod) orgs need to be flushed at the start of this workflow to correctly import the current state of the Sandbox (Dev) org.


The following **GET** APIs are called to fetch the current state of the org:

- [Get List of Blueprints](https://api-docs.logik.io/#logik-io-admin-api-blueprints-blueprint)
- [Get List of Fields](https://api-docs.logik.io/#get-list-of-fields)
- [Get List of Rules](https://api-docs.logik.io/#get-list-of-rules)

Once the current state is retrieved, the following **DELETE** APIs are used to remove all existing configuration:

- [Delete a Blueprint](https://api-docs.logik.io/#delete-a-blueprint)
- [Bulk Delete Fields](https://api-docs.logik.io/#bulk-delete-fields)
- [Bulk Delete Rules](https://api-docs.logik.io/#bulk-delete-rules)

These actions are irreversible and should only be run in verified production environments.

Once that is completed, the workflow proceeds with gathering the current state of the Sandbox (Dev) org.

To avoid unnecessary API calls, the GET all Blueprints API is called and then checks the updated time/date stamp against the blueprints in the directory. Only blueprints that have been updated or are new will then be called by the GET Blueprint API. The same logic is followed for the fields and rules directories.

## Commits and Branching

![Screenshot 2025-06-12 at 2 13 22 PM](https://github.com/user-attachments/assets/ef03eadb-edcb-4b15-b702-2698a9a4d576)

## Re-Importing Back Into ServiceNow CPQ

ServiceNow CPQ requires ZIP files to follow a very specific structure, one that is only guaranteed when the ZIP is generated using either:

- The **ServiceNow CPQ Interface GUI Export** button, or  
- The **ServiceNow CPQ Admin API**

This is because ZIP files created manually (e.g., using your operating system’s compression tools) may include unwanted nesting or temporary system files that ServiceNow CPQ cannot process correctly.

### Best Practice

Always use the original `.zip` export generated by the API. This workflow handles that for you automatically.

> **Do not modify the ZIP creation logic in the workflow.**  
> Altering this part may result in failed reimports or corrupted deployments.

