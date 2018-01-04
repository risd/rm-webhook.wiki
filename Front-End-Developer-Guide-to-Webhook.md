# Front End Developer Guide to Webhook

RISD Media Webhook sites use a single CMS to manage multiple domains. The difference in these doamins comes at the template layer, which decides what content of the CMS to diplay, and how to display it.

This document outlines how to use RISD Media's Webhook system to publish to multiple domains from a single Webhook site.

- Initial site setup
- Development flow
- Adding features


### Intial site setup

`rm-wh create my-site`

- Create a new site in the RISD Media Webhook system
- `my-site.risd.systems` is the local site generated from the command
- This local site directory is made from a copy of the [webhook-generate](https://github.com/risd/webhook-generate) repository


`cd my-site.risd.systems`

- This is our site directory that we will work out of


`git init`

- Establish a git repository to manage the site directory


`git flow init`

- Set up `git flow` using the default branch naming scheme


`git checkout develop`

- Start by working on the develop branch


`rm-wh deploys:set my-site.risd.systems`

- Set up the domain that will be used for tracking the development version of the site.
- This deploy configuration will be used when deciding which domain the templates should be built for. Since we are on the `develop` branch, we are setting the bucket to build to using the `develop` branch snapshot.


### Development flow


`rm-wh serve` || `npm start` || `work.command`

- This will initialize a process that allows us to work on the templates for this branch of the repository.
- The process is a local server that accepts requests at `localhost:20002` and shows the built site using the templates in the `templates/` & `pages/` directory of `my-site.risd.systems`.
- When we are ready to share our progress with others, kill the command using `ctrl + c`, or closing the terminal window and terminating the process.


`git commit && git push`

+ Commit changes made to the templates and share with them with other teammates by pushing them to github.


`rm-wh deploy` || `npm deploy` || `deploy.command`

- Deploy the templates to `my-site.risd.systems` to share progress with stakeholders.
- This will create a zip file of the directory and push it to the server for subsequent builds. Since we are currently on the `develop` branch, the templates are stored as a `develop` snapshot.
- The bucket that is deployed to was defined using `rm-wh deploys:set`.


`git flow release start 1.0.0`

- When the templates are ready for their first release to the general public, we can make a release branch to review the work.
- The purpose of the release branch is to have a common place that will become the head of the master and develop branches.
- The release branch is made from the head of the develop branch.


`git add package.json && git commit -m 1.0.0`

- Be sure to bump the `package.json` version number and make any additional commits to prepare for the deploy.


`git flow release finish 1.0.0`

- When the templates have been reviewed and verified to be publishable, the release can be finished.
- This sets the master and develop branch to be the last commit on the release branch.


`git checkout master && rm-wh deploys:set my-site.risd.edu && rm-wh deploy`

- Set the deploy bucket for the master branch, and deploy the local templates.



### Adding features

`git flow feature start new-module`

- When the time comes to work on a new addition to the site, the work for that can be encapsulated in a feature branch.
- This will create a new branch off of develop, with the name `feature/new-module.


`rm-wh deploys:set f-new-module.my-site.risd.systems`

- In order to share progress, we can set a deploy bucket for this branch of templates.
- The naming convention is to start with subdomain that beings with `f-` followed by a brief title for the new feature, followed by the development domain.


`git commit && git push`
`rm-wh deploy` || `npm deploy` || `deploy.command`

- Commit and push changes to github as progress is made.
- Use the deploy command when changes are ready to be shared on the bucket configured for the branch, `f-my-module.my-site.risd.systems`.


`git flow feature finish new-module`

- When the goal of this branch is completed, and its new feature is designed & developed, we can finish using the branch.
- This will merge the commits of the `feature/my-module` branch into the `develop` branch.
- Work can pick up with the typical development flow.