
## Commit History & Contributor Tracking

As long as each team member uses their **personal ServiceNow CPQ login** (rather than a shared account), the GitHub workflow can accurately capture **who made changes**.  
However, GitHub Actions will only reflect the identity of the user defined in the workflow variables.

### Dynamic Commit Attribution
To improve traceability, you can dynamically set the Git commit identity using a list of known contributors.  
This can be done by updating the following workflow variables at runtime:

```yaml
GIT_USER: <GitHub username>
GIT_EMAIL: <GitHub email>
```

> This allows the commit history to reflect the actual user who triggered the workflow, improving auditability and collaboration.

---

### Git Diffs: Visualizing Changes

GitHub will automatically highlight changes in blueprint, field, and rule files:

- 🟩 **Green** = Added lines  
- 🟥 **Red** = Removed lines

![Git diff example](https://github.com/user-attachments/assets/53fb6df1-3aa2-423c-a4cd-0308723d963c)

To view all historical changes across the org:

1. Go to the **main page** of the version control repository.
2. Click on the **total number of commits**.

![Commit history](https://github.com/user-attachments/assets/556cb9aa-6a36-4d23-8313-d0697880c15c)

Once in the commit history view, you can filter commits by date to narrow down changes over time.
![Date filter](https://github.com/user-attachments/assets/ef46b1dc-eec6-49cb-a4a2-2e3267078ded)