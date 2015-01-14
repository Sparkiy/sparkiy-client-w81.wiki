## Overview

This features lets users know what have changed since the last update. 

Changelog is generated directly from github by each client. All clients need to take note of when update occurred. When they detect new version is installed, they pull all changelogs from last used application version up to the current version.

### Using the API

We are using GitHub API to retrieve changelogs from official repository. Changelogs are grouped by client type and then by release versions.

To get specific changelog, client must request it with following GET command:

```
https://api.github.com/repos/Sparkiy/sparkiy-client/contents/Changelogs/:client/:version.json
```

- `:client` determines to which client do changelogs belong (eg. _WindowsStore_)
- `:version` determines what version to retrieve changelogs for (eg. _1.3.0_) check out [[Versioning]] for more details about versions format

To get all available changelogs, client must request if with following GET command:

```
https://api.github.com/repos/Sparkiy/sparkiy-client/contents/Changelogs/:client/
```

- `:client` determines to which client do changelogs belong (eg. _WindowsStore_)

This will return all available changelogs for requested client.
