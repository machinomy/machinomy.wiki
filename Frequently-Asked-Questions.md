**Q (June 2018):** Does Machinomy support ERC20 tokens?

**A:** No at the moment. But we plan to support ERC20 on summer 2018. The latest version which works with ERC20 is 1.5.0 (1.5.0 on npm, code - https://github.com/machinomy/machinomy/tree/48a68e508415c4b07c8a15f5ff85e67cfc834160 )

***

**Q (June 2018):** I've received many warnings like 

> ├── UNMET PEER DEPENDENCY pg@^7.4.1

> └── UNMET PEER DEPENDENCY sqlite3@^4.0.0

> npm WARN machinomy@1.9.6 requires a peer of db-migrate-pg@^0.3.0 but none was installed.

> npm WARN machinomy@1.9.6 requires a peer of db-migrate-sqlite3@^0.2.1 but none was installed.

> npm WARN machinomy@1.9.6 requires a peer of pg@^7.4.1 but none was installed.

> npm WARN machinomy@1.9.6 requires a peer of sqlite3@^4.0.0 but none was installed.

Should I install these dependencies?

**A:** You can skip these warnings if you don't want to use postgresql or sqlite as a storage. Machinomy use [nedb](https://github.com/louischatriot/nedb) storage by default. For example, if you want to use sqlite, you should install `db-migrate-sqlite` and `sqlite3` packages.