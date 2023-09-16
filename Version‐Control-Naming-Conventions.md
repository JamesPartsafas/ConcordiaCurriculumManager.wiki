Source: https://namingconvention.org/git/

# Branch Naming

Must:

* Include a short descriptive summary in imperative present tense
* Use Hyphens for separating words

May:

* Include the work type: feature, refactor, bugfix, hotfix, etc.
* Include corresponding ticket/story id (e.g. from Jira, GitHub issue, etc.)

Suggested Format:
> {work type e.g.}/{2-3 word summary}/{story or ticket id}_

Example:

`feature/oauth-migration/ATL-244`

# Commit Message Naming 

Consist of two parts:

* Subject: Short informative summary of the commit
* Body: More detailed explanatory text if needed

### Subject:
* Short and descriptive (max 50 chars)
* Capitalized
* In imperative present tense
* Not end with period
* Link it to a story (issue) by using #
* If you worked with other people you may want to use @username to mention that the other person contributed

Example:

`#5 Implement frontend UI for sign-in page`

### Body:
* Separated with a blank line from the subject
* Explain what, why, etc.
* Max 72 chars
* Each paragraph capitalized

Example:
```
Implement proper authorization for each service on development phase to validate during the API call. #issue-number

Access right management is used to check proper authorization to access an API by an employee or the employer.
```


# Pull Request Naming

Consists of two parts:

* Title: Short informative summary of the pull request
* Description: More detailed explanatory text describing the PR for the reviewer

### Subject:
* Short and descriptive summary
* Start with corresponding ticket/story id (e.g. from Jira, GitHub issue, etc.)
* Should be capitalized and written in imperative present tense
* Not end with period

Suggested Format:
> #[Ticket_ID] PR description

Example:

`#CLS-23 Add Edit on Github button to all the pages`


### Description:
* Separated with a blank line from the subject
* Explain what, why, etc.
* Max 72 chars
* Each paragraph capitalized

```
This pull request is part of the work to make it easier for people to contribute to naming convention guides. One of the easiest way to make small changes would be using the Edit on Github button.

To achieve this, we needed to:
- Find the best Gitbook plugin which can do the work
- Integrate it in all the pages to redirect the user to the right page on GitHub for editing
- Make it visible on the page so users can notice it easily
```