# Freefall 中文版 Windows 构建

本仓库仅提供 GitHub Actions 构建脚本和来源说明。汉化与悬浮界面来自 [XR-stb 提交的 Freefall PR #59](https://github.com/colonelpanic8/freefall/pull/59)，构建固定使用 [583c4823](https://github.com/XR-stb/freefall/tree/583c4823a48ec22411567fccdcd30c99d35580bb)。原作者 Ivan Malison，[Freefall](https://github.com/colonelpanic8/freefall) 采用 MIT 许可证，便携包中附有 LICENSE。

这是基于社区草稿的非官方构建，程序未经数字签名。部分错误信息和诊断内容仍为英文。开始实时任务会涉及屏幕内容和桌面操作，请先确认共享范围和权限。

在 Actions 中选择 Windows 工作流并运行。构建使用标准 Windows x64 机器和源码中的 Cargo.lock。成功后可在对应运行页面下载便携包，保留 3 天。请将两个 exe 解压到同一目录，运行 `freefall.exe --mode windows --bar --no-mic --no-wake-word` 启动悬浮界面。可在托盘菜单中切换语言。
