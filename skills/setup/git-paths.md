# Git paths for the policy repository

Step 7 of the setup skill uses this file. Each section states the commands and the pages for
GitHub and for GitLab. Run a command only after the user agrees.

## Create the remote

Check whether the provider CLI is present and signed in. For GitHub, run `gh auth status`.
For GitLab, run `glab auth status`. Exit 0 means that the CLI is present and signed in.

**The CLI is signed in.** Propose the command that creates an empty private repository, and
run it after the user agrees. Use `<owner>/<name>` when the repository belongs to a GitHub
organization, and `<name>` for the user's own account.

| Provider | Command |
|----------|---------|
| GitHub | `gh repo create <owner>/<name> --private` |
| GitLab | `glab repo create <name> --private` |

Read the HTTPS URL of the new repository from the command output. When the output holds no
HTTPS URL, ask the user for the URL.

**The CLI is absent, or not signed in.** Ask the user to create an empty private repository
in the browser, without a README, a license, or a `.gitignore` file:

- GitHub: <https://github.com/new>
- GitLab: <https://gitlab.com/projects/new>

Then ask for the HTTPS URL of the repository. A repository URL is not a secret.

## Grant the repository to the GitHub App

The GitHub App of the install sees only the repositories that its installation selects. Tell
the user:

1. Open the installation settings of the Calethia GitHub App. For a personal account, open
   <https://github.com/settings/installations>. For an organization, open the organization
   settings, then **GitHub Apps**.
2. Select **Configure** next to the Calethia app.
3. Under **Repository access**, add the new repository, then save.
4. Tell Claude when the change is saved.

Then repeat the connect command of step 7.7.

## Token mode

Tell the user to create the token on a machine account or service account when one exists.
Limit the token to the one policy repository, and set an expiration date.

**GitHub.** Open <https://github.com/settings/personal-access-tokens/new>.

1. Set **Repository access** to **Only select repositories**, and select the policy
   repository.
2. Under **Repository permissions**, set **Contents** to **Read-only**. GitHub adds
   **Metadata: Read-only** to each token.
3. Select no other permission at first. On an install that registers a push webhook, the
   connect command can fail with `GitHub refused the webhook registration`. Then edit the
   token, set **Webhooks** to **Read and write**, and run the connect command again.

**GitLab.** Open <https://gitlab.com/-/user_settings/personal_access_tokens>.

1. Create a legacy personal access token.
2. Select the `read_api` and `read_repository` scopes. Calethia uses `read_api` to check the
   branch and `read_repository` to sync.
3. Select no other scope.

The user copies the token and pastes it only at the hidden prompt of the connect command in
their own terminal. Claude never sees the token.
