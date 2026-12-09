# Kadence Oracle VM retry

Tries to launch the Oracle Cloud Always Free ARM VM "Kadence" (1 OCPU / 6 GB / 100 GB (resize up later), Ubuntu 24.04)
on a schedule using GitHub Actions, so it keeps running when your PC is off.
When the VM is up (or the launch is blocked) it opens an issue (GitHub emails you) and disables itself.

## Setup

1. Push this folder to a GitHub repo (private is safest; see "Minutes" below).
2. Repo -> Settings -> Secrets and variables -> Actions -> New repository secret. Add these 6 secrets
   (values come from your local `~/.oci/config` and `~/.ssh`):

| Secret | Where to find it |
|---|---|
| `OCI_USER` | `user=` line in `~/.oci/config` |
| `OCI_TENANCY` | `tenancy=` line |
| `OCI_FINGERPRINT` | `fingerprint=` line |
| `OCI_REGION` | `region=` line |
| `OCI_KEY_PEM` | the whole contents of the `.pem` file named by `key_file=` |
| `SSH_PUBLIC_KEY` | contents of `~/.ssh/control-hub.pub` |

3. Actions tab -> "Kadence VM retry" -> Run workflow (test run). The last line of the log tells the result.
4. Once it works, disable the local scheduled task so two things do not try at once.

## Minutes

- Each run loops: one launch attempt every 5 minutes for about 5h40m, and a new run starts every 6 hours.
- This needs a **public** repo (unlimited free Actions minutes). On a private repo it would use the 2000 free minutes in under 6 days; switch to one attempt per run first.

Never commit the `.pem` key or the OCI config. `.gitignore` blocks them.
