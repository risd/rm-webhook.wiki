### Requirements & Installation

In order to use the `rm-wh` tool, the computer must have [`node` & `npm`][node-npm] commands available. 

To install:  `npm install rm-webhook --global`

Additionally, the interface anticipates finding a JSON file of configuration at `~/.risdmedia/wh.json` & `~/.risdmedia/gcloud.json`. The contents of these JSON files should match the contents of the `risd.systems configuration - wh.json` & `risd.systems configuration - gcloud.json` documents in the shared RISD Media 1Password vault. They can be downloaded directly from 1Password, and pasted into `~/.risdmedia/`. The contents of the `wh.json` & `gcloud.json` files are used to pass in common configuration options, which can each be overridden when executing `rm-wh`.

`git` is also a core piece of how the `rm-wh` tool is designed to work. This document will speak to a git branching model by the name of [git-flow][git-flow].

[node-npm]:https://nodejs.org/en/download/
[git-flow]:https://github.com/nvie/gitflow