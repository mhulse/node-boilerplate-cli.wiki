## Publishing as an npm package:

```bash
# If not already, login:
$ npm adduser
# Bump version number in `package.json` …
# … and publish on npm:
$ npm publish
```

## Symlink to `/usr/local/bin/`

During development it’s convenient to make the symlink on our path point to the entry point for the app:

```bash
$ npm link
# When done, remove link:
$ npm unlink
```

## Updating to latest deps

1. Clone repo
1. `cd` to repo
1. Run `npm update`
1. Run `npm audit fix --force`
1. Run `npm audit` to make sure you’re up-to-date
1. Run `npm outdated` to see what needs updating
1. If packages are old, use `npm i <package-name>@latest`
1. To test, run `npm link`
1. When done testing, run `npm unlink`
1. Install (from GitHub) production CLI code using `npm i [USER]/[REPO] -g`
1. Rinse. Wash. Repeat.

## Install using ssh

For users with access to this repo:

```bash
$ npm i git+ssh://git@github.com/mhulse/node-boilerplate-cli.git#master -g
```

## Links

* [Building command line tools with Node.js](https://developer.atlassian.com/blog/2015/11/scripting-with-node/)
* [Tim Pettersen / bitbucket-snippet](https://bitbucket.org/tpettersen/bitbucket-snippet)