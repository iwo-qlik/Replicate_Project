# Replicate task promotion kit

Promote Qlik Replicate tasks from DEV to PROD with GitHub and Qlik Enterprise Manager (QEM).
A task is changed in DEV, exported to Git as a JSON file, reviewed in a pull request, and
imported into PROD by a manual workflow run. Only changed tasks are imported, and endpoints
and credentials never enter Git.

This is sample code from a pilot. Test it in a non-production environment first.

## What is inside

| Path | Purpose |
| --- | --- |
| `scripts/` | Four bash scripts that log in to QEM and export or import tasks. |
| `.github/workflows/` | Five manual workflows: runner check, QEM login check, export from DEV, promote to PROD, baseline from PROD. |
| `tasks/` | One JSON file per task. Starts empty. |
| `.gitattributes` | Keeps scripts and JSON on LF line endings, which matters on Windows. |

Each script and workflow starts with a comment block that explains what it does and what it needs.

## Set it up

1. **Create a private repository** and copy these files into its root.
2. **Install a self-hosted GitHub runner** on a machine that can reach QEM. On Windows it needs
   Git for Windows (for bash and curl) and `jq`, both on the machine PATH.
3. **Trust QEM's certificate** on that machine, and use the host name printed on the certificate.
4. **Create two GitHub Environments**, `dev` and `prod`, with these values:

   | Name | Type | `dev` | `prod` |
   | --- | --- | --- | --- |
   | `QEM_HOST` | Variable | QEM host name | QEM host name |
   | `REPLICATE_SERVER` | Variable | DEV server name in QEM | PROD server name in QEM |
   | `QEM_USER` | Secret | `user@domain` | `user@domain` |
   | `QEM_PASSWORD` | Secret | password | password |

   Use `QEM_PAT` instead of the user and password if QEM uses OpenID Connect.
5. **Verify**: run *Runner check*, then *QEM login check*, from the Actions tab.
6. **Baseline once**: run *Baseline from PROD*. It exports every PROD task into `tasks/`, tags the
   commit `promoted-prod`, and imports the same files into DEV.

## A routine change

1. Edit and save the task on DEV.
2. Run *Export tasks from DEV* with the task names, then merge the pull request it links to.
3. Run *Promote Replicate tasks* with **dry_run** ticked and check the file list.
4. Run it again with dry_run unticked. Each task is stopped, then imported.
5. Start the task on PROD and check it.

## Things to know

- Every workflow is started by hand. Promotion only runs from `main`.
- The `promoted-prod` tag marks the last promoted commit. Only files that changed since it are imported.
- A task that does not exist in PROD yet is blocked unless you tick **allow_new**.
- Imported tasks stay stopped. Starting them is left to you.
