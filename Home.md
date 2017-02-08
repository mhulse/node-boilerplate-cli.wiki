## Development notes

Publishing as an npm package:

```bash
# If not already, login:
$ npm adduser
# Bump version number in `package.json` …
# … and publish on npm:
$ npm publish
```

### Symlink to `/usr/local/bin/`

During development it’s convenient to make the symlink on our path point to the entry point for the app:

```bash
$ npm link
# When done, remove link:
$ npm unlink
```