## ServiceNow CPQ Fields, Rules, and Blueprints CI/CD Management Example Repository

This repository contains an example code base for managing **Fields**, **Rules**, and **Blueprints** in **ServiceNow CPQ** through GitHub Actions and ServiceNow CPQ Admin APIs to automate the backup and deployment of your ServiceNow CPQ Org. It serves as a solid starting point and reference implementation for building your own ServiceNow CPQ continuous integration and development workflows.

## Current Limitations

> **Note:** The current implementation does **not** support the following features, as they require additional development using ServiceNow CPQ Admin APIs:

- Product Pickers
- Sets
- Tables
- Extended or Dynamic Picklists
- Transaction Manager
- Rules with Scripts (Advanced Rules)
- Enrichments

If you attempt to run the GitHub Action to export data from a ServiceNow CPQ org that relies on any of the above features, the conversion step will either fail or produce incomplete YAML and directory tree.  **Ensure your ServiceNow CPQ Org does not include these features before running the Action.**

## Environment Requirements

All configurable products referenced by blueprints **must already exist** in the following environments:

- **Sandbox (Dev)**
- **Staging (Test)**
- **Main (Prod)**

The import and deploy action will fail if any referenced products are missing from these environments.

## Usage Notes & Best Practices

#### Do Not Manually Add Extra Fields, Rules, and Blueprints

Treat this repository as a **production-like environment**. Any manual addition of fields, rules, and blueprints (outside of GitHub Actions) will:

- Disrupt Git diffs  
- Cause confusion for collaborators
- Potentially damage the repo beyond recovery 

Always create or modify fields, rules, and blueprints via the **ServiceNow CPQ UI** or **ServiceNow CPQ Admin APIs** before running the GitHub Action workflow.