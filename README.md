# gitops

What should run in each environment, as image digests. Part of a proof of concept: see [`delivery`](https://github.com/poc-myci/delivery).

The delivery platform commits here after a promotion has been approved. The cluster checks the signatures itself, so a manual edit here cannot start an unapproved image. To roll back, revert a commit.
