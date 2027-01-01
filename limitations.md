# Limitations & next steps

> [!NOTE]  
> This project's "reference repository" is [Cardano's `CIPs` repository on GitHub](https://github.com/cardano-foundation/CIPs): a target of exponentially increasing review from unpredictable sources (via near-daily submitted issues and PRs) on group-edited, peer-reviewed technical standards documents.

## What happened in the reference repository?

For 6 months (through November 2026) this tool has provided broadly useful statistics, including:

* observation of total review volume over time (e.g. a recently produced [3-year summary](https://github.com/rphair/repo-review-stats/tree/main/reports/CIPs-trends))
* workflow observation: potentially balancing workload between editorial reviewers
* relative contributions of community reviewers: to identify & potentially compensate top contributors

The current month at the time of this writing (December 2026) has seen new review patterns which significantly inflate the measured text volume of certain reviews beyond the uniqueness or relative value of the review comments themselves.  These consist of:

1. (a lesser effect) quotations in comments (Markdown `>` beginning a line, similar to HTML `<blockquote>`) which overwhelm the amount of original writing in that comment;
2. (a greater effect) trivial corrections to long Markdown passages — adjusting line spacing, correcting spellings & typos, recommending single word choices or additions — which include the entire updated passage in the size of the review comment.

## How can we adjust our review analytics accordingly?

Though these 2 factors didn't substantially affect summaries or reports already posted here, continuing these through December 2026 and beyond would require 2 new features to address each anomaly:

1. stripping out quotations before measuring the review size;
2. counting review text between delimiters ```` ```suggestion ```` and ```` ``` ```` as the [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) (minimum number of single-symbol edits) to its original text obtained from the GitHub API.

Since change # 2 would require a rewrite of the intentionally simple [`rr-collect`](https://github.com/rphair/repo-review-stats/blob/main/rr-collect) user-level shell script into a JavaScript project — to include the only acceptably efficient Levenshtein distance calculation algorithm ([ka-weihe/fastest-levenshtein](https://github.com/ka-weihe/fastest-levenshtein)) — it will now also be logical to:

3. move both the data collection <ins>and</ins> reporting (currently with the [`rr-report`](https://github.com/rphair/repo-review-stats/blob/main/rr-report) script) into the reference repository itself: to run as a [GitHub workflow](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows) like other consistency checks & reports already implemented there.

Change # 3 is also essential for social and professional reasons; most importantly:

* The GitHub CI code would then be subject to peer and editorial review before including it in the reference repository: which would include agreement to accept results as a fair analysis of review.
* Once approved and included there, these analytics would then have proper status to use in official project reporting and to fairly answer long-term questions about funding distribution for the project.

## When can the necessary improvements be made?

> [!IMPORTANT]  
> Until asserted by the reference repository owner _and/or_ other editorial reviewers that these statistics are desirable in the long term, the code here will remain as a proof-of-concept _but with **no further updates**_ to the [generated reports](https://github.com/rphair/repo-review-stats/tree/main/reports).

Making these changes before proceeding with any further statistics is vital to our community of reviewers because:

* All editorial reviewers should feel free reviewing according to their own styles, without having to think how they might be either penalised or unduly rewarded for making "trivial" corrections: especially since "triviality" is highly subjective & generally even small changes contribute to document quality.
* In most repositories (including our reference `CIPs` repository) work is mostly volunteered, from experts with little free time on their hands — and therefore these community members, as well as editors, should never be troubled by the results of an analytic algorithm which allowed "gaming" results of potential economic value.

This will also be a requirement to continue "trend" results beyond the [3-year histogram](https://github.com/rphair/repo-review-stats/tree/main/reports/CIPs-trends#current-result) recently generated:

* Though the progression over the already-charted time period will still be valid, the attenuation from the above 2 factors (long quotes + big diffs for little changes) will cause a reduction in review volume as soon as this update is made.
* Therefore, an updated histogram including December 2026 and any future months must then be completely regenerated: to avoid a discontinuity at that time between the charted figure and the real review contribution that it represents.

### Step 1: Strip quotations from all review text

The sizes of GitHub comments — no matter whether they are taken from issue/PR original text, comments thereafter, or items in a code review — have so far been taken from the length of the `.body` field in each GitHub API element: a single string, with lines delimited by `\n` or `\r\n`, and with `>` beginning each adjacent line of a quote.

This stripping may be non-trivial because of a variety of syntax patterns acceptable to the GitHub UI to indicate a quotation, e.g.:

* HTML equivalents to the Markdown `>` syntax
* anything including & following an email reply header: see this [example](https://github.com/cardano-foundation/CIPs/pull/12#issuecomment-678678933).

Therefore, though the requirement is simple:

* It can't be implemented hastily because of the number of special cases involved.
* A side-by-side check of a large representative data set would be needed — between the original and filtered comments — to ensure the filtering is being done completely and fairly in all of these cases... above all we must ensure that no uniquely produced content is being filtered out.

This is [an example](https://github.com/cardano-foundation/CIPs/pull/1371#issuecomment-8003271182) of a disproportionately long quote in a review comment: no harm from a single instance, but able to throw off contribution measurement when occurring repeatedly or habitually from certain reviewers or in other common circumstances.

### Step 2: Include only Levenshtein distance of suggested changes

As tentatively measured in late December 2026 (commit [`b919bd6`](https://github.com/rphair/repo-review-stats/commit/b919bd6cc0ec85763b38dfa049e56fe2c708f6b4)), review change suggestions disproportionate in size to the affected text can account for tens of thousands of "characters" monthly in review sizes: mainly inflating contributions from the many-pointed reviews beginning in this period.  These include:

* spelling corrections on long lines: very short change suggestions within text passages containing hundreds of characters;
* changes to line spacing, heading levels, list format, or numbering; often applied repeatedly in review and therefore multiplied in effect: again, often affecting long passages.

Generally these are interspersed with technical review suggestions: and since *editors must feel free* to comment constantly on document spelling, grammar, and formatting, to measure all aspects of review we must apply an algorithm that reliably calculates the size of ***any*** deliberate change vs. the original:

1. The original context — the part affected by the reviewer's ```` ```suggestion ```` text, displayed in red on the GitHub UI before the "suggestion" in green — is readily available from the GitHub API data structure (though not currently extracted or measured).
1. The `.body` field of that array therefore needs to be stripped of its `suggestion` text before including it in the total review size.
1. Then the Levenshtein distance of each `suggestion` block is calculated vs. the targeted text, and accumulated in the total review size along with the size of the remaining text in the review comment.

The last 2 steps must be done iteratively since each review comment [can contain more than one](https://www.google.com/search?q=can+a+github+comment+contain+more+than+one+suggestion+block) `suggestion` block: and in general each of these will have a different Levenshtein distance from the original.

Unfortunately for our deliberately simple `bash` implementation, the Levenshtein calculation algorithm is most readily available only in proper development languages (particularly JS via `npm` from [ka-weihe/fastest-levenshtein](https://github.com/ka-weihe/fastest-levenshtein)) and inaccessible in the simple shell-script + `jq` arrangement of the current tool version.  Therefore a platform change will be needed, which corresponds perfectly to the next requirement:

### Step 3: Re-homing into the reference repository workflow itself

Simply rewriting the current utility from UNIX shell scripts into a JS-based language would allow adding the Levenshtein algorithm and would run much more efficiently, but would still suffer the following problems if continuing to run externally to the reference repository by arbitrary users' own privileges:
* After several months of unabated increase to the current total review volume on our reference repository, the necessary bandwidth from the GitHub API to a user desktop requires a continuous Internet connection for over ½ hour (and rising).
* This often leads to HTTP failures from GitHub API over mobile-based connections, as well as landline broadband in less developed countries.
* Therefore any reliable tool running from a user endpoint would have to constantly check for failure conditions resulting from a chaotic environment: different types of GitHub tokens, TCP connections over unreliable media, and more.

#### Running from within target repo will eliminate network problems

Running the resulting JS utility from within a [**GitHub Actions Workflow**](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows) would take place on a consistently generated container environment and transfer data over GitHub's own internal network: both providing consistency to the results and eliminating the end-user network as a source of difficulty in generating **and** accessing these reports.

#### Elimination of any user software or platform requirements

This would also make the reported data available over the web browser, while giving at least repository contributors (editors) the ability to regenerate the reports upon request... all without requiring the basics of a Linux environment, as we have so far, to extract raw data or prepare custom reports.

### Proposed design based on search of possible approaches

With endorsement by stakeholders on the reference repository — _**first** confirming_ that the result would be desirable by editors and our contributing community — the following AI Internet searches suggest an adaptable design that would run efficiently and work similarly to existing tooling on our reference repository:

([how can github ci script create file in repository where more than one maintainer's approval is required to merge pull requests](https://www.google.com/search?q=how+can+github+ci+script+create+file+in+repository+where+more+than+one+maintainer%27s+approval+is+required+to+merge+pull+requests))

This suggests that we should avoid the usual recommendation to create a "GitHub App" with "GitHub App token" because of the requirement that these be approved and issued by the centralised (and currently unknown) owners of our reference repository.

This is a serious restriction because our reference repository requires approval of 2 collaborators (none of our designated "editors" have "owner" privileges) before any file can be created or updated... therefore impossible to do automatically.  The results would have to be available only through the output of the workflow scripts themselves.

([how would github ci script output be read online](https://www.google.com/search?q=how+would+github+ci+script+output+be+read+online))

That output would be available on the Actions tab: which, on our reference repository, is already being used for consistency checks of standards documents, broken link checking, etc.  This would provide links to regenerate the source data ("collection") or manually re-run the analytics ("reporting").

([how can github CI scripts keep persistent data](https://www.google.com/search?q=how+can+github+CI+scripts+keep+persistent+data))

This is an issue because these two processes must be kept separate for consistency reasons:

1.  The review collection (`rr-collect` in this version) only needs to happen daily at most, likely on a time schedule like UNIX `cron`: because this collects *all* data that might be used in reporting: conserving the GitHub servers' processing and network usage to avoid rate limiting.
2.  The review reporting (`rr-report` in this version) will need to happen on demand: since every report may cover a different time period, with different GitHub users selected: as in our existing reports.  (This may also happen on a time schedule with settings for a default report.)

So the program in step 1 must leave persistent data for step 2, _**without** using files_ in the GitHub repo: which limits us to "built-in GitHub storage features" — with "GitHub Actions Cache" particularly recommended for dependent modules that run separately within 7 days.

([how can github ci scripts keep temporary data in actions cache](https://www.google.com/search?q=how+can+github+ci+scripts+keep+temporary+data+in+actions+cache))

This suggests our currently used `review.txt` file (storing timestamp, reviewer, size and URL) can be replaced efficiently by an array of key-value pairs which will persist for 7 days: so the most recently generated data will always last through the next daily update _and_ supply all data needed by the reporting tool.

([how can github scripts be run at time-of-day intervals](https://www.google.com/search?q=how+can+github+scripts+be+run+at+time-of-day+intervals))

This confirms that GitHub Workflow has something like `cron` which can be used both to invoke the data-collection script daily and to generate automatic reports over any time interval.

### Questions?  Ideas?  Special requests?

Please post any feedback or recommendations to: https://github.com/rphair/repo-review-stats/issues
