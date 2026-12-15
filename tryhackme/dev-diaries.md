# Dev Diaries

**Platform:** TryHackMe

**Status:** Solved

The room started with a single domain, `marvenly.com`. The site was intentionally offline, so I worked from passive DNS sources, archived pages, and Git history.

## 1. Find the development subdomain

I used passive subdomain enumeration as my starting point:

```bash
subfinder -d marvenly.com
```

The results included `admin`, `www`, and `uat-testing.marvenly.com`. I followed the UAT hostname because UAT commonly stands for user acceptance testing, which fit the room’s development theme. Certificate Transparency records offered another source of candidate hostnames.

## 2. Identify the developer

I looked up `uat-testing.marvenly.com` in the Wayback Machine and read the footer of an archived page. The footer credited `notvibecoder23`. That gave me a developer handle to look up on GitHub, where I found the `marvenly_site` repository. The archive gave me a name, and the repository gave me a history to investigate.

## 3. Review the commit metadata

The repository’s commit history recorded an author email. GitHub displays the commit’s author metadata in the patch view, which I could reach by appending `.patch` to the commit URL. In a local clone, the equivalent inspection is:

```bash
git log --pretty=fuller
```

The output shows the author and committer separately. I matched the author metadata to the developer lead from the archive.

## 4. Find why the project was abandoned

I read through the commit messages for clues about the project’s status. One explained that a payment dispute led to the project being abandoned. A separate message about removing a signature pointed me toward the last clue.

## 5. Recover the hidden signature

A commit titled “removed my signature, ready for deployment” pointed to the footer in `index.html`. Examining the commit's diff and the historical file showed a hidden signature in an HTML comment. The comment contained the room flag.

These Git commands show the two relevant views. Replace `<commit>` with the hash of the signature-removal commit.

```bash
git show '<commit>' -- index.html
git show '<commit>^:index.html'
```

The first view isolates the change to `index.html`. The second reads the file from the parent commit, so I can see the removed comment in the context of the original footer. The diff and the older file both explain why the signature was absent from the latest version.

## Takeaway

An offline site can still leave a trail across certificate records, web archives, and source control. Git history can preserve attribution and file contents after the deployed page changes. When reviewing a removal, check the diff and both file revisions.
