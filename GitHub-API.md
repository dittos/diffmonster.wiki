## PullRequestReview

* Belongs to PullRequest
* Has many PullRequestReviewComments
* Has state (`PENDING`, `COMMENTED`, `APPROVED`, `CHANGES_REQUESTED`, `DISMISSED`)
* You cannot create PullRequestReview if there is `PENDING` PullRequestReview (should submit or dismiss it to create another review)

## PullRequestReviewComment

* Belongs to PullRequestReview
* Attached to `(commit id, path, position)`

## Fetching all pull request review comments

[List comments on a pull request](https://developer.github.com/v3/pulls/comments/#list-comments-on-a-pull-request)

This list does not contain comments on `PENDING` PullRequestReview.