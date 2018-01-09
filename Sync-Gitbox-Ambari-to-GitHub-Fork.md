Based on: [Keep repos in sync](https://github.com/hapylestat/ambari/wiki/Create-remote-under-sub-ref-and-keep-it-in-sync)

If you have any host/router, you can configure it to sync fork repo for you, without any need to do this every time, every day yourself. 

To to this: 
- `mkdir ambari && cd ambari`
- `git init --bare`
- `git remote add gitbox https://gitbox.apache.org/repos/asf/ambari.git`
- `git config -e`; Fix remote as following: 

```ini
   [remote "gitbox"]
         url = https://gitbox.apache.org/repos/asf/ambari.git
         fetch = +refs/heads/*:refs/heads/*
```

Changes `fetch = +refs/heads/*:refs/remotes/gitbox/*` => `fetch = +refs/heads/*:refs/heads/*`

This would force git to checkout all refs directly as your heads

- `git remote add github https://github.com/username/ambari.git`

Add cron task to execute 2 commands below: 

- `git fetch gitbox`
- `git push github $(git branch)`

or use such bash-script
```bash
#!/bin/bash

GIT_DIR=/git-data
GIT_REPO=ambari
GIT_REMOTE=gitbox
GIT_GITHUB=github

echo -n Syncing "$GIT_REPO" for "$GIT_REMOTE" remote...
pushd $GIT_DIR/$GIT_REPO 1>/dev/null 2>&1
/usr/bin/git fetch $GIT_REMOTE 1>/dev/null 2>&1
if [ $? -eq 0 ]; then
  echo OK
else
  echo FAILED
fi

REMOTES=$(git branch)

echo -n Syncing to GitHub ....
/usr/bin/git push ${GIT_GITHUB} $REMOTES

popd 1>/dev/null 2>&1
```

