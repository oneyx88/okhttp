# OkHttp LCA Case Versions

这个目录保存附件中 OkHttp case 对应的源码版本。

- `manifest.json` 记录 case、issue、PR、bug 前 commit 和 fix commit。
- 每个源码目录默认是 bug 前版本，也就是用于 bug 定位任务的目标版本。
- 当前共包含 16 条完整 case 的 bug 前版本源码快照。

目录命名格式：

```text
<case-id>-pr-<pr-number>-issue-<issue-number>-buggy-<base-sha8>/
```

这些目录是从 GitHub commit archive 解压得到的源码快照，不包含 `.git` 历史。
