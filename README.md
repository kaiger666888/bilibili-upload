# bilibili-upload 📺

OpenClaw Skill：将本地视频文件上传到哔哩哔哩（Bilibili）。

## 功能

- ✅ 自定义标题、描述、标签上传视频
- ✅ 支持选择不同分区（tid）
- ✅ 基于 biliup 实现可靠上传
- ✅ 自动处理 Windows 编码问题
- ✅ 路径自动展开（支持 `~`）

## 依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| Python | 3.8+ | 运行上传脚本 |
| biliup | latest | B站上传工具 |

### 安装

```bash
pip install biliup
```

## 快速开始

### 1. 首次登录（仅需一次）

```bash
biliup login
```

使用哔哩哔哩 App 扫描二维码完成登录，Cookie 自动保存。

### 2. 上传视频

```bash
python scripts/upload.py /path/to/video.mp4 \
  --title "视频标题" \
  --desc "视频描述" \
  --tags "标签1,标签2,标签3" \
  --tid 138
```

### 3. 在 OpenClaw 中使用

将此 Skill 安装到 `~/.openclaw/workspace/skills/bilibili-upload/`，Agent 会自动识别并激活。

## 常用分区 ID

| ID | 分区 |
|----|------|
| 138 | 日常 |
| 124 | 生活 |
| 171 | 科技 |
| 95 | 娱乐 |
| 188 | 美食 |
| 208 | 影视 |
| 210 | 体育 |
| 201 | 动画 |
| 15 | 音乐 |
| 189 | 知识 |

## 注意事项

- Windows 上需先设置编码：`chcp 65001`
- 设置环境变量 `PYTHONIOENCODING=utf-8` 避免 Unicode 错误
- 登录需要交互式终端显示二维码，首次需手动操作
- 上传后视频需经过 B站审核才会显示

## 目录结构

```
bilibili-upload/
├── SKILL.md          # 技能描述（Agent 读取）
├── README.md         # 本文件
├── CHANGELOG.md      # 版本记录
├── scripts/
│   └── upload.py     # 上传脚本
└── .clawhub/
    └── origin.json   # ClawHub 元数据
```

## License

MIT
