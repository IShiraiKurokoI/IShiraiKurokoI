# Profile cards setup

The cards are generated daily at 00:00 UTC and can also be updated with
**Actions > Update cards > Run workflow**.

1. Create a classic personal access token for this GitHub account with `repo`
   and `read:user` scopes. Authorize it for any relevant organizations that
   require SSO. These scopes grant access to private repositories, so use a
   dedicated token and keep it secret.
2. In this repository, open **Settings > Secrets and variables > Actions**
   and add a repository secret named `PROFILE_STATS_PAT` containing the token.
   Never paste the token into the README, workflow, an issue, or a chat.
3. Ensure Actions are enabled and the workflow may write repository contents,
   then run **Update cards** manually once. The initial SVGs are placeholders
   until the first successful run.

The generated SVGs are committed to this public repository. Private activity
counts and language names or proportions derived from private repositories
can therefore become public, although the token itself is not included.
Review the cards before sharing them if this is a concern.

The action can only access data permitted by the token and GitHub's API.
Language statistics cover the first 100 accessible, non-forked owned
repositories, not all contributions to others' repositories. Private
contribution counts can also depend on GitHub profile visibility settings.
If the token is missing or card generation fails, the workflow fails without
replacing the existing cards.
