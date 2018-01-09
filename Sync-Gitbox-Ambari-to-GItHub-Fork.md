Based on: [Keep repos in sync](https://github.com/hapylestat/ambari/wiki/Create-remote-under-sub-ref-and-keep-it-in-sync)

If you have any host/router, you can configure it to sync fork repo for you, without any need to do this every time, every day yourself. 

To to this: 
- `mkdir ambari && cd ambari`
- `git init --bare`
- `git remote add gitbox https://gitbox.apache.org/repos/asf/ambari.git`
- `git config -e`; Fix remote as following: 

[remote "gitbox"]
        url = https://gitbox.apache.org/repos/asf/ambari.git
        fetch = +refs/heads/*:refs/heads/*
Changes `fetch = +refs/heads/*:refs/remotes/gitbox/*` => `fetch = +refs/heads/*:refs/heads/*`

This would force git to checkout all refs directly as your heads

- `git remote add github https://github.com/username/ambari.git`

Add cron task to execute 2 commands below: 

- `git fetch gitbox`
- `git push $(git branch)`



