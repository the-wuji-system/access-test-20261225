# Some Notes

## 1. Working boundary

- Prefer the narrowest operation that solves the requested task.
- Read-only checks should be separated from write operations.
- Any external write, publication, permission change, or deletion should be explicit and confirmed.
- Keep credentials, private tokens, personal addresses, and unrelated account details out of repositories and logs.

## 2. Repository workflow that feels reliable

- Start from a clean local repository state.
- Write changes into a dedicated file instead of mixing unrelated notes into README.
- Stage only the files intended for the commit.
- Review the staged diff before committing.
- Rebase onto the current remote branch when local history and remote history have diverged.
- Push only after the local commit message and content are ready.

## 3. Separation between authentication and authorship

- Authentication decides whether the machine can connect to GitHub.
- Git author metadata decides who appears on the commit.
- An SSH key is a machine credential, not a reason to publish personal contact information.
- For public repositories, use the repository's public identity rather than private email or personal details.

## 4. Practical caution for a public test repository

- A public repository should be treated as permanently visible unless later removed.
- Do not include local paths, device identifiers, internal services, private plans, or personal messages.
- Example-sensitive configuration should be replaced with placeholders.
- After pushing, verify the remote file and latest commit from the repository side, not only from the local shell.

## 5. Things worth doing next

- Keep this repository as a clean connector test case.
- Add future experiments under separate files or folders.
- Record only general workflow lessons, not private context.
- Remove or archive the test repository if it is no longer needed.
