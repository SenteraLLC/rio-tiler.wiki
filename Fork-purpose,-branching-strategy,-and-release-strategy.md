The SenteraLLC fork of rio-tiler is intended to maintain an `aoi` tile clipping feature that is [an unwelcome feature](https://github.com/developmentseed/titiler/discussions/376#discussioncomment-2545463) upstream.

## Branching strategy

We'd like to avoid drift from the upstream repo, and we'd like the opportunity to periodically update this repository. Our branching strategy is to:
1. Keep SenteraLLC/rio-tiler:main synced with cogeotiff/rio-tiler:main
2. When we'd like to periodically update this fork, branch from the most recent upstream tagged release or upstream `main` commit (depending on whether there are post-release contributions we're interested in). We'll call this the `Update Branch`™.
3. Branch *again* from `Update Branch` to host development work. We'll call this `Dev Branch`™. If `Update Branch` is named `4.1.10-upgrade`, for instance, perhaps `4.1.10-upgrade-dev` would be your `Dev Branch`. Commit all changes to this branch.
4. PR from `Dev Branch` into `Update Branch`. This will give us a sane way to code review all changes made to the upstream branch on a periodic basis.

## Release strategy

Make GitHub releases to capture our deployed build state. Use the schema `{most recent upstream tag}-{git SHA of `main` if different than tag}-{nonce}`. For example: `4.1.10-abc1234-0` for a release branched from post-`4.1.10` commit `abc1234`. For a release that's branched directly from tag `4.1.10`, just name it `4.1.10-0`.