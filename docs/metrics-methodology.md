# Engineering activity: definitions and verification

**Snapshot date:** 2026-10-09  
**Account:** [K-aynan](https://github.com/K-aynan)  
**Source:** Authenticated GitHub REST Search API with access to the relevant private repositories. All queries returned `incomplete_results: false`.

## Verified counts

| Scope | Issues opened | Pull requests opened | Pull requests merged |
| :-- | --: | --: | --: |
| Khorion organization | 140 | 280 | 246 |
| ArcFoundryhq organization | 741 | 2,410 | 2,366 |
| Outside these two organizations (public) | 2 | 8 | 5 |
| **All accessible repositories** | **883** | **2,698** | **2,617** |

These are **events attributed to GitHub account K-aynan**. They are not issue counts from every author in the organization, a measure of handwritten code, change quality, or production deployments. Automated and AI-assisted engineering may produce events attributed to this account.

## Reproduction

Use a credential with read access to all repositories in the desired scope. An unauthenticated request **undercounts private contributions**.

Perform an authenticated GET request to this endpoint with the query URL-encoded:

    https://api.github.com/search/issues?q=ENCODED_QUERY&per_page=1

Read the JSON `total_count` field and verify that `incomplete_results` is `false`.

| Scope | Opened issues query | Opened PRs query | Merged PRs query |
| :-- | :-- | :-- | :-- |
| All accessible | `author:K-aynan is:issue` | `author:K-aynan is:pr` | `author:K-aynan is:pr is:merged` |
| Khorion | `org:Khorion author:K-aynan is:issue` | `org:Khorion author:K-aynan is:pr` | `org:Khorion author:K-aynan is:pr is:merged` |
| ArcFoundryhq | `org:ArcFoundryhq author:K-aynan is:issue` | `org:ArcFoundryhq author:K-aynan is:pr` | `org:ArcFoundryhq author:K-aynan is:pr is:merged` |

For the same snapshot, public-only author queries returned **2 issues**, **8 opened PRs** and **5 merged PRs**. These explain the misleading public stats card from the previous profile README.

## Update and security policy

- This is a **dated snapshot**, not an auto-updating feed. Reverify and update the README table, `assets/engineering-activity.svg`, this file, and all dates together.
- Do not place GitHub tokens, installation credentials, private repository source, or operational details in a public profile repository.
- Any future automatic refresh needs correctly scoped, read-only access to the private organizational repositories. A workflow with access only to the public profile repo must **not** overwrite these counts with public-only numbers.
- Count work attributed to this GitHub account separately from work authored by other people and bots. Distinguish PRs opened from PRs merged.

References: [GitHub GraphQL contributions reference](https://docs.github.com/en/graphql/reference/users#contributionscollection) and [profile contribution visibility](https://docs.github.com/en/account-and-profile/reference/profile-contributions-reference).
