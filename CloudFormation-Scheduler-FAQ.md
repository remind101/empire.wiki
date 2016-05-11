As of 0.11.0, Empire uses CloudFormation to provision AWS resources. The existing non-CloudFormation scheduler is now deprecated and will be removed in the 1.0 release of Empire. Existing users are encouraged to migrate their applications to the new CloudFormation backend.

### Why?

When we first built Empire, ECS had just been made generally available and CloudFormation didn't have support for any of the ECS resources, so we had to use the raw AWS api's to provision services and task definitions.

Over time, this has grown increasingly cumbersome to maintain, and forced Empire to become a state manager, like Terraform and CloudFormation. Moving resource state management to CloudFormation opens up a lot of possibilities for Empire moving forward, since it reduces the scope of what we have to build and maintain.

### What about existing applications?

With the 0.11.0 release, CloudFormation becomes the default backend for _new_ apps, but existing applications will continue to use the old backend, until you migrate those applications to CloudFormation. You can follow the steps outlined in the [[Scheduler Migration Guide]] to migrate applications to CloudFormation.