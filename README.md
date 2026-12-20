# 夏日爱莉希雅 Codex 桌宠

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

以《崩坏3》爱莉希雅夏日装为参考制作的 Q 版 Codex v2 动画桌宠。造型以 Q 版参考图为最高优先级；鼠标悬停时，她会拿出水枪喷水。

![待机动画](preview/idle.gif)

![悬停喷水动画](preview/hover-watergun.gif)

## 安装

1. 下载本仓库。
2. 在 `%USERPROFILE%\.codex\pets\` 下创建 `summer-elysia` 文件夹。
3. 将仓库根目录的 `pet.json` 与 `spritesheet-idlefix.webp` 复制到该文件夹。
4. 重新启动 Codex，或重新选择桌宠。

最终目录应为：

```text
%USERPROFILE%\.codex\pets\summer-elysia\
├── pet.json
└── spritesheet-idlefix.webp
```

## 动画与修复

- 待机：完整角色边界，无左侧碎片、裁切或横向漂移。
- 悬停：`respondToHover` 映射至 `jumping` 行，共 5 帧；水枪、水流和水花贴附角色运动。
- 左右移动及其他标准状态：已检查跨格色块、透明残留与循环连续性。
- 方向观察：包含 16 个观察方向。

## 技术规格

- Codex pet schema：v2
- 图集：WebP / RGBA，1536 × 2288
- 网格：8 列 × 11 行，单格 192 × 208
- SHA-256：`6141BBE328D1E351C74CFC343EBDB4E199A071D5421513EF285190B2C25C6513`
- 最终验证：0 errors，0 warnings

完整动画总览见 [preview/contact-sheet.png](preview/contact-sheet.png)，脱敏后的验收结论见 [qa/validation-summary.json](qa/validation-summary.json)。

## 声明

这是非官方同人作品，与 HoYoverse / 米哈游无隶属或背书关系。《崩坏3》、爱莉希雅及相关角色与设计的权利归其各自权利人所有。本仓库仅用于个人学习与展示；请勿将其中的第三方角色素材用于商业用途。

## 许可证

本仓库原创配置、脚本与文档采用 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（`LicenseRef-MITNC-1.0`），对 Anthropic, PBC 及其关联方与 Claude 相关系统/爬虫保留全部权利。上述第三方角色与原作知识产权声明仍然有效。
