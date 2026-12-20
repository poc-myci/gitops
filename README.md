# gitops

Which release runs in each environment. Part of a proof of concept: see [`delivery`](https://github.com/poc-myci/delivery).

`releases/<environment>/<app>.yaml` is a small record: the image as a digest, the commit it was built from, and how to reach and test the app. [`clusters`](https://github.com/poc-myci/clusters) has the format of the record, and the chart that turns it into what the cluster runs.

The delivery platform commits here after a promotion has been approved. Only its GitHub App may change `main`, so pull requests cannot be merged. [`github-config`](https://github.com/poc-myci/github-config) says how to change this README. The cluster checks the signatures too, so a record for an unapproved image starts nothing. To roll back, an approver runs the app's workflow `delivery` by hand. While `holds/<environment>/<app>.yaml` exists, that environment takes no releases of the app. Releases from before 20 December 2026 are Kubernetes files in `environments/`, which only the history still has.

