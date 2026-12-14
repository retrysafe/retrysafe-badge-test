# retrysafe-badge-test

[![RetrySafe](https://retrysafe.com/badge/retrysafe-badge-test.svg)](https://retrysafe.com/report/retrysafe-badge-test)

A test repository for the [RetrySafe GitHub Action](https://github.com/retrysafe/retrysafe/tree/main/action), pinned to v0.1.0.

It runs RetrySafe's demo server from `@retrysafe/tester`, set up in `server.json` to pass each action's key on to its stand-in provider. The Action loses replies on purpose, sends each request again, and counts what really happened. Each run on main uploads its report, signed with the job's GitHub identity, and the badge above shows the latest signed result.
