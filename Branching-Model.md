## Purpose

This page discusses the current branching model used in this project. This model approach was suggested when the project first started and explains its importance really well. There is an article written about it with Git in action and why Git is the right choice for version control. You can find the article here: http://nvie.com/posts/a-successful-git-branching-model/

Inheriting the right branching model has a huge impact on how teams collaborate and manage software releases. The design has to be clear as well as prevent any misconceptions on future plans. Understanding the model also helps teams communicate more efficiently and prioritize work better.

Once it's understood, merge conflicts decrease significantly, allowing faster deployments.   

## Model

![](https://github.com/Redgram/redgram-for-reddit/blob/master/images/branching_model_trans.png)

### Explanation

The branches are represented by the arrows above the blue timeline. There are four types of branches:

- `master`
- `release`
- `dev`
- `feature`

A`master` branch is basically what the end user see. A merge done to this branch must be be reversed until the next release. 

A`dev` branch is a continuous development branch. All updated code has to be merged into it before pointing it to another release branch. It has to be thought of as the branch reflecting the most recent release, or the most recent merge with master. 

A`release` branch has the state and ongoing development of the *next release.* As soon as the `dev` is branched out into the release branch, the `dev` should not be touched (or `feature`, except for future releases). A release branch is usually created when there is a plan to finalize all changes and get ready for user exposure. Once the release branch is ready, it is merged back into `dev` and **only** bug fixes should be committed against it (this bug fix is sometimes skipped). At the end of a release, changes are pushed into both `master` and `dev`.

A `feature` branch is branched out from `dev` only. Once a feature is developed (like adding a button to an activity), it is merged back into `dev`. There could be more than one feature branch for the next release as well as others for future releases. The `dev` branch should wait before creating and merging into a new release branch until all feature branches set out for the next release are ready and merged into it. If a release branch was scheduled, then development is continued on the release branch (feature branches for this scheduled release would end).  

### What's really happening

The circle represents a working unit. A working unit is continuous as long as the tip of the arrow preceding it exists. Otherwise, it is considered a new working unit. In the case of a `release` branch, a new unit means the start of a new release and has a copy of the latest code from `dev`. In a `feature` branch, it is considered to be a new feature. The `dev` and `master` are never ending; they start together and die when the project stops developing.

Before release, the `release` branch is merged back into `dev` to ensure integration. At this point, all major changes in code have to be in `dev` and the `release` branch is only touched in case of bug fixes which also can be merged again into `dev` with no issues. If a merge was to happen on `master` from `release`, it must also happen on `dev`.     

The term *next release* is now what used to be the *future release*. The next time `dev` branches out into `release`, it's the start of a new version unit (notice how the last release unit has no arrow pointing at it). This also means that once the `release` is merged back into 'dev', the term *next release* becomes *this release*, and hence ends up at `master`.