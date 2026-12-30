---
name: github-actions
description: 创建或修改 GitHub Actions 工作流、处理 Actions 缓存时使用。规定 action 版本必须最新、name 必须用英文、缓存只留最新一份。
---

# GitHub Actions 规范

## action 版本

引用的 action 一律用最新稳定版本，新增或修改前先核对官方仓库的 release tag：

```bash
gh api repos/actions/checkout/releases/latest --jq .tag_name
```

## 命名

workflow、job、step 的 `name:` 一律用英文，写成动词开头的祈使短语：

```
Checkout code / Install dependencies / Build and push images / Health check / Deploy / Report version
```

`steps.<id>` 这类标识符本就是英文，不受影响。工作流内的注释与运行时日志文案继续用中文，按标点符号规范书写。

## 缓存

仓库的缓存总量默认上限为 10 GB，超出后先删最久未读取的，7 天没有读取的自动删除。同一用途、同一平台只保留最新一份。

- 缓存按分支和标签隔离，默认分支的缓存所有运行都能读取。跨版本复用的缓存只在默认分支的运行中保存，其他分支、标签和 PR 只读取。
- 用 `actions/cache/restore` 读取，用 `actions/cache/save` 保存。两步的 `path` 必须一致，用 YAML 锚点共用。
- 新缓存保存成功后，删除同前缀的旧缓存。所在 job 设 `actions: write`，检出时设 `persist-credentials: false`。
- 缓存键以用途和平台开头，变化的哈希放在后面，`restore-keys` 使用不含末尾哈希的前缀。
- 只缓存重新获取或编译较慢的依赖，保存前去掉项目自身的产物。
- 发版任务的清理步骤设 `continue-on-error: true`。

```yaml
- name: Restore dependencies
  id: deps
  uses: actions/cache/restore@<最新版本>
  with:
    path: &deps-paths |
      <依赖目录>
    key: deps-${{ runner.os }}-${{ runner.arch }}-${{ hashFiles('<锁文件>') }}
    restore-keys: |
      deps-${{ runner.os }}-${{ runner.arch }}-

# 构建步骤

- name: Save dependencies
  if: github.ref == 'refs/heads/master' && steps.deps.outputs.cache-hit != 'true'
  uses: actions/cache/save@<最新版本>
  with:
    path: *deps-paths
    key: ${{ steps.deps.outputs.cache-primary-key }}
- name: Delete superseded caches
  if: github.ref == 'refs/heads/master' && steps.deps.outputs.cache-hit != 'true'
  shell: bash
  env:
    GH_TOKEN: ${{ github.token }}
    GH_REPO: ${{ github.repository }}
    KEY: ${{ steps.deps.outputs.cache-primary-key }}
    PREFIX: deps-${{ runner.os }}-${{ runner.arch }}-
  run: |
    gh cache list --ref "$GITHUB_REF" --key "$PREFIX" --limit 100 --json id,key \
      --jq 'if any(.[]; .key == env.KEY) then .[] | select(.key != env.KEY) | .id else empty end' |
      while read -r id; do gh cache delete "$id"; done
```

### 标签触发的发版

标签的运行只启动默认分支上的同一工作流，构建和发布在默认分支的运行中进行，并检出标签对应的提交。启动步骤设 `shell: bash`，job 设 `actions: write`：

```bash
gh workflow run release.yml --ref master -f tag="$GITHUB_REF_NAME"
```
