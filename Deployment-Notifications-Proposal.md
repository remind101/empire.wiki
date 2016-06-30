Historically, deployments to Empire are asynchronous in nature and are considered "complete" once we've submitted the new release to the scheduling backend. For the CloudFormation backend, this means the new template has been submitted (doesn't wait for the update to complete) and for the legacy ECS backend it means the ECS services have been updated with the new task definitions. This has some potentially negative UX, because you need to poll `emp ps` to see if your deployment is actually running or not.

I'd like to change this so that deployments to Empire are considered "complete" once the new release is actually running.

* For `emp deploy`, this means that the command wouldn't return until the release is running on the cluster (or superceded by another release).
* For GitHub deployments, this means the deployment status wouldn't be updated to the **success** state until the release is running on the cluster.

## Plan

### Step 1 - Status updates in the deployment stream

It would be useful to see more information in `emp deploy`. In this step, we'd augment the [scheduler.Scheduler#Submit](https://github.com/remind101/empire/blob/b836b09383b94ec45dc0ad087b8221d7a035978e/scheduler/scheduler.go#L121) interface method to be:

```diff
- Submit(context.Context, *App) error
+ Submit(context.Context, *App, chan Event) error
```

This will allow implementors to send status updates back to Empire, which Empire can then put in the `emp deploy` stream. For example, deploying using the CloudFormation backend might look like this:

```console
$ emp deploy remind101/acme-inc:master
master: Pulling from remind101/acme-inc
420890c9e918: Already exists
a3ed95caeb02: Already exists
1e14aab0083d: Already exists
4393485f2bb3: Already exists
556458f8fa34: Already exists
da2292ebf3f2: Already exists
Digest: sha256:12abf9149a0db85e12d1e8d160baa4a25043b53b63b1433a1d57f6f7154e7515
Status: Downloaded newer image for remind101/acme-inc:master
Status: Created new release v2 for acme-inc
Status: Updating "dev-acme-inc" stack
Status: Stack updated
```

### Step 2 - Wait for ECS deployments to stabilize

In this step, we'll change the CloudFormation backend to wait for the ECS deployments to transition to the PRIMARY state. Basically, when we submit a new template to CloudFormation, we'll set some outputs that include the id of the ECS deployments that were created. The backend would then wait for those deployments to either become PRIMARY, or INACTIVE (meaning another release made this one obsolete).