### Introduction

This is a very high level overview of the _(mostly)_ weekly Dapp Deployment schedule. I will not go into the exact details of our infrastructure or the various moving parts that are required for the Dapp to function properly, as those are outside the scope of these instructions.

What I'm going to outline here is, how using [`chewie`](https://github.com/JoinColony/chewie), you can deploy a new version of the Dapp either on the `qa` instance _(running on the `goerli` network)_, `staging` or `production` _(running on `mainnet`)_

### Chewie

Our internal slack bot, [`chewie`](https://github.com/JoinColony/chewie), listens in the `#qa` channel for commands related to deployments and builds.

Possible commands:
- `!build <goerli|mainnet> <commit_hash>` builds a image destined for either the `goerli` or `mainnet` using the specified `commit_hash`
- `!deploy <qa|staging|production> <commit_hash>` deploy a built image to one of the specified instances.

_Note: that each instance is tied to a network, so `qa` only runs on `goerli`, while `staging` and `production` always run on `mainnet`_

### Automatic Builds

Every commit _(well... actually merge, since you can't, and shouldn't, commit directly)_ into `master` will trigger an automatic `mainnet` build of the Dapp using that commit hash. This is done through CI.

There's nothing else you need to do here, as once CI passes that image can be deployed into either `staging` or `production`.

### Manual Builds

Commits Feature or fixes branches don't trigger an automatic build, as we found that would put too much of a strain on our CI system and would waste a bunch of computational resources.

Usually, if you want to test a feature you're working on, on `qa`, you would usually build a image from your latest branch commit, then deploy it to `qa`:
1. Build your image: `!build goerli <commit_hash>`
2. Once the image is built, deploy it: `!deploy qa <commit_hash>`

A second usage of manual builds is reverting production to an earlier version, especially one that didn't get it's own automatic build.

That way you would do it:
1. Build a `mainnet` image from an already-existing commit: `!build mainnet <older_commit_hash>`
2. Once built, deploy your image, first onto `staging`: `!deploy staging <older_commit_hash>`
3. If everything's good, then put that image into `production`: `!deploy production <older_commit_hash>`

### Deployments

Deployments can only be done with built images, so before starting any deployment, on any instance, you first have to build the appropriate image.

_Note: that images are tied to they're instance. `qa` with a `goerli` built image, while `staging` and `production` run on `mainnet` builds._

This is a usual route you would take to deploy your feature branch into `production`:
1. Build a image of your latest commit, in your feature branch: `!build goerli <commit_hash>`
2. Once built, deploy it on `qa`: `!deploy qa <commit_hash>`
3. All's good, now merge your branch into `master`
4. This will trigger an automatic build of a `mainnet` image
5. Once that build passes, test your new image on `staging` with `mainnet` data: `!deploy staging <commit_hash>`
7. Now it's time to release onto the world. Deploy it into `production`: `!deploy production <commit_hash>`

_Don't forget to write some release notes :)_

### Release Notes

On every [release](https://github.com/JoinColony/colonyDapp/releases) we push out, we follow two basic guidelines:
- Dapp versions follow [`semver`](https://semver.org/)
- User-facing features have to be noted, along with the PR number that added that feature in.

Example:
- [x] [#1234](#) Added cool new features

Every [release entry](https://github.com/JoinColony/colonyDapp/releases) is split into _(more or less)_ three categories:
- _New features_, detailing PRs that added features that didn't exist previously
- _Fixes_, detailing PRs that add fixes to existing functionaly
- _Contracts_, informing the colony owners / users if a contract upgrade is required to be able to use the newly added features

On special occasions we've also added a _Regressions_ and _Deprecated_ categories, but those are to be treated on a case by case basis

### Permissions

Not all Slack uses have permissions to _order_ [`chewie`](https://github.com/JoinColony/chewie) to build or to deploy images _(obviously...)_

In order to do that, you'll have to talk to an admin to give you those permissions. Either [@area](https://github.com/area), [@chmanie](https://github.com/chmanie) or [@rdig](https://github.com/rdig) can help you with that.