# Dev Diaries

**Platform:** TryHackMe

**Status:** Solved

The room started with a single domain, `marvenly.com`. The site was intentionally offline, so I worked from passive DNS sources, archived pages, and Git history.

## 1. Find the development subdomain

I ran `subfinder -d marvenly.com` to enumerate subdomains through passive sources. The results included `admin`, `www`, and `uat-testing.marvenly.com`. The UAT hostname was the lead I followed because UAT commonly stands for user acceptance testing. Certificate Transparency records were another way to look for candidate hostnames.

## 2. Identify the developer

I looked up the UAT hostname in the Wayback Machine. The footer of an archived page credited the developer as `notvibecoder23`, which gave me a GitHub account to investigate. That led to the `marvenly_site` repository.

## 3. Review the commit metadata

The repository's commit history exposed the email address recorded for the author. GitHub can display that metadata in a commit's patch view by appending `.patch` to the commit URL. In a local clone, `git log --pretty=fuller` shows the author and committer fields separately.

## 4. Find why the project was abandoned

The commit messages provided the context missing from the offline site. One explained that the project was abandoned over a payment dispute.

## 5. Recover the hidden signature

A commit titled “removed my signature, ready for deployment” pointed to the footer in `index.html`. Examining the commit's diff and the historical file showed a hidden signature in an HTML comment. The comment contained the room flag.

In a local clone, `git show <commit>` displays the diff. To inspect the file just before that change, use `git show '<commit>^:index.html'`.

## Takeaway

An offline site can still leave a trail across certificate records, web archives, and source control. Git history can preserve attribution and file contents after the deployed page changes. When reviewing a removal, check the diff and both file revisions.
