## <strike>Scheduled tasks</strike> [Done](https://github.com/remind101/empire/pull/919)

This may not necessarily be built into Empire itself, but maybe as a separate daemon that you can run that consumes the [Empire API over RPC](https://github.com/remind101/empire/issues/711)

## <strike>Custom CloudFormation resources</strike> [Done](https://github.com/remind101/empire/pull/855)

See https://github.com/remind101/empire/issues/810

## <strike>CloudFormation scheduling backend</strike> [Done](https://github.com/remind101/empire/pull/803)

https://github.com/remind101/empire/issues/578

## <strike>Build on demand</strike> [Done](https://github.com/remind101/empire/pull/747)

Within the GitHub Deployments integration, we could integrate with a docker build system (e.g. Conveyor) to build Docker images from git sha's on demand.

## <strike>Support Docker logging drivers</strike> [Done](https://github.com/remind101/empire/pull/731)

Now that ECS has support for configuring logging drivers and options, we can move to something more configurable and allow users to use something other than the json-file driver.


## <strike>Extended procfiles</strike>

We'd like to support an "extended" procfile format. The first iteration of this will likely start with only allowing health checks to be configured. https://github.com/remind101/empire/pull/696 may be a pre-requisite to make this easy.

See https://github.com/remind101/empire/wiki/Extended-Procfile-Roadmap for more information.

## Slack interface

We'd like to provide a native Slack slash command built into Empire for perform operations. See https://github.com/remind101/empire/pull/708 for a work in progress implementation.


## GRPC based API

The current API is a re-construction of the [Heroku Platform API](https://devcenter.heroku.com/articles/platform-api-reference) and we use a fork of the [hk](https://github.com/heroku/hk) client. As Empire has grown, we've begun to outgrow the constraints of the Heroku API.

To avoid server/client boilerplate, I would suggest that we move to a GRPC based API and client. GRPC also handles bi-directional streaming well, which means we could get rid of the Hijack hacks for interactive runs.

## ACL

We'd like to have the ability to provide granular access control, so that teams only have access to the bare minimum.

See https://github.com/remind101/empire/wiki/ACL-Proposal

## Action Confirmations

We'd like to be able to wrap security sensitive actions with a confirmation check (maybe via push notification), so that if an employee's laptop is compromised, or an access tokens is leaked, an attack could not gain access to our infrastructure.

See https://github.com/remind101/empire/wiki/Action-Confirmations-Proposal