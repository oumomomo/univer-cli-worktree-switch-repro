# Univer Viewer worktree → trunk 状态污染复现

本仓库用于复现 `univer-cli` Viewer 在同一页面内切换 scope 时的渲染状态隔离问题：

1. trunk 初次打开时显示正确；
2. 切换到一个 ready worktree；
3. 不刷新页面，立即切回 trunk；
4. 地址栏/分支选择器已经回到 trunk，但画布仍残留或混入刚才 worktree 的渲染状态；
5. 刷新浏览器后，trunk 恢复正确。

## 复现文件

Release asset：

- `Costco-Worktree-Switch-Viewer-Repro.univer`
- SHA-256：`10366246fbb89d0ca61a3f4c8a286357a977db4348de815b026c01fde462c241`

该 `.univer` 文件自身包含复现所需的 trunk 与 worktree 历史；无需额外 sidecar 文件。

## 环境

- macOS 15.1 (24B83)
- Google Chrome 151.0.7922.109
- `univer 0.4.2 (a673d87)`
- Slide Unit：`i6RYfr`
- trunk Slide head revision：`278`
- ready worktree：`wt-mso9uhsk-cz8zd3`
- worktree name：`optimize-page14-only`
- worktree Slide head revision：`280`

## 完整复现步骤

下载 Release 中的 `.univer` 文件后执行：

```bash
univer doctor --json
univer worktree list ./Costco-Worktree-Switch-Viewer-Repro.univer --json
univer open ./Costco-Worktree-Switch-Viewer-Repro.univer --unit i6RYfr
```

打开最后一条命令输出的 Viewer URL，然后：

1. 保持 scope 为 trunk，进入 Slide 14（`14 | Result validation`），确认页面初始显示正确。
2. 使用 Viewer 的 worktree/分支选择器切换到 `optimize-page14-only`（`wt-mso9uhsk-cz8zd3`）。
3. 等待 worktree 内容完成渲染。
4. **不要刷新页面**，从选择器切回 trunk。
5. 观察：选择器已经显示 trunk，但 Slide 14 仍残留或混入刚才 worktree 的布局/图表渲染状态，和直接加载 trunk 的结果不一致。
6. 刷新浏览器页面。
7. 观察：刷新后 trunk 恢复正常。

## 预期结果

每次切换 trunk/worktree 都应重新绑定并渲染目标 scope 的完整快照；切回 trunk 后，应立即与冷启动加载 trunk 的结果一致，不需要浏览器刷新。

## 实际结果

同一 Viewer 会话中，从 worktree 切回 trunk 后，画布继续复用前一个 scope 的部分渲染上下文。scope UI 已切换，但画布状态没有完全重建；只有刷新浏览器后才恢复。

## 判定要点

- 不是 trunk 数据被永久修改：刷新后 trunk 正常。
- 不是静态数据差异：同一 trunk 在冷加载与热切换后的视觉结果不同。
- 问题集中在 Viewer scope 切换后的运行时状态清理/重新挂载。
