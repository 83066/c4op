# 仓库迁移通知 / Repository Moved

本仓库已规范化并迁移至新地址：

👉 **[https://github.com/83066/openpilot](https://github.com/83066/openpilot)**（默认分支：`opc4`）

---

### comma four (c4) 一键安装地址（新）

在 c4 **自定义软件（Custom Software）** 中输入：

```
https://installer.comma.ai/83066/opc4
```

### SSH 手动安装 / 切换分支

```bash
rm -rf /data/openpilot
git clone --single-branch --branch opc4 --depth 1 https://github.com/83066/openpilot.git /data/openpilot
sudo reboot
```

> 说明：由于 comma 官方安装器（`installer.comma.ai/<user>/<branch>`）要求仓库名规范为 `openpilot`，原 `c4op` 仓库已正式迁移至 `83066/openpilot`（`opc4` 分支），后续所有功能更新均在新仓库维护。
