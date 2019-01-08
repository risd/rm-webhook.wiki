There are two ways to update the code that publishes each site on our platform. `rm-wh update` & `rm-wh update-sites`.

**`rm-wh update`**

This command is useful for updating a single site that you have a local copy of on your disk.

The command is run from within the local directory of a risd.systems site, and uses [`risd/webhook-generate`][risd/webhook-generate] to update the `libs`, `tasks`, `options` directories, & `package.json`. This process only adds files. It does not remove existing files that go beyond what is considered in the [generate repo][risd/webhook-generate].

Use the `--generate` flag to override the default value used to obtain the generate repository used to update the site. This can be a URL to a tarball archive, or an npm package string that will be used to get the tarball of the appropriate release to use when updating.

For example:

`rm-wh update` will use the default `generate` value defined in `~/.risdmedia/wh.json` to execute the update.

`rm-wh update --generate=@risd/webhook-generate@2.0.0` will use to `2.0.0` version of `@risd/webhook-generate` to execute the update.


**`rm-wh update-sites {site-matching-string}`**

This command is useful for updating any number of sites at a time, as well as apply migrations that put the site repository in line with what the generate repository expects. A migration is any change that will not be captured as part of the typical update process. This includes changes to files that are not apart of the generate code base, or files that do not reside in the `libs`, `options`, or `tasks` directories.

This command can be run from within any directory. The update starts by asking for the user's credentials. It processed to create a list of sites to update using the `site-matchnig-string` issued with the command. This string is passed through [`minimatch`][minimatch] and compared to all sites on the risd.systems platform. Any matches will be added to the list of sites to update. Every site in the resulting site list is then updated. The update starts by cloning the repo from gibhub via SSH, creating a hotfix branch from master to apply the update, applys the update, checks out the `develop` branch and merges in the hotfix branch, runs the deploy command (`npm run deploy`), and pushes the `develop` branch to Github. If all of this succeeds, the same is done for the master branch. Once a site is fully updated and deployed, its local directory is removed, and the next site in the update list is updated.

Migrations are promises that are run after the update is applied to the repository. These can be added to the [rm-webhook/migrations.js][rm-webhook-migrations] file. Migrations are stored under a key which represents the version number they should be applied to. For example, the [`2.2.7` migrations](https://github.com/risd/rm-webhook/blob/master/migrations/index.js#L12) will be applied to any site that is upgrading to a version greater than or equal to `2.2.7`, from a version lower than `2.2.7`.

The sites that are being updated must have `rm-wh github` value set.

Use the `--generate` flag to override the default value used to obtain the generate repository used to update the site. This can be a URL to a tarball archive, or an npm package string that will be used to get the tarball of the appropriate release to use when updating.

Updating all sites can be accomplished by running:

```rm-wh update-sites '!edu*'```

Since the [`edu`][edu] site is a mono repo of many packages, not just a webhook site like all of the other sites on risd.systems are. To update all other sites in a one off manner, one could execute all of the following commands:

```
rm-wh update-sites '*sei*'
rm-wh update-sites '*from-oit*'
rm-wh update-sites '*critical*'
rm-wh update-sites '*weekend*'
rm-wh update-sites '*undergraduate*'
rm-wh update-sites '*policies*'
rm-wh update-sites '*nature-lab*'
rm-wh update-sites '*liberal-arts*'
rm-wh update-sites '*identity*'
rm-wh update-sites '*-graduate-welcome*'
rm-wh update-sites '*president*'
rm-wh update-sites '*graduatestudy*'
rm-wh update-sites '*info*'
rm-wh update-sites '*commencement*'
rm-wh update-sites '*editorial*'
cd risd-edu/packages/risd-core && rm-wh update
```


[risd/webhook-generate]:http://github.com/risd/webhook-generate
[minimatch]:https://www.npmjs.com/package/minimatch
[rm-webhook-migrations]:https://github.com/risd/rm-webhook/blob/master/migrations/index.js
[edu]:http://github.com/risd/risd-edu