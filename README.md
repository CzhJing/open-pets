# Open Pets — Codex 宠物合集

![Ysera 预览](伊瑟拉.gif)

本仓库收录了一系列适用于 [Codex CLI](https://github.com/openai/codex) 的自定义宠物，安装后即可在终端中陪伴你编码。

## 当前收录宠物

| 宠物 | ID | 描述 |
|------|-----|------|
| 🐉 Ysera | `ysera` | 一只小巧的绿色梦境小龙，带有紫色翼鳍和月牙状角冠。 |

## 快速开始

### 1. 克隆仓库

```bash
git clone https://github.com/CzhJing/open-pets.git
cd open-pets
```

### 2. 安装宠物

将 `pets` 目录下的所有宠物文件夹复制到 Codex 的宠物目录：

```bash
# macOS / Linux
cp -r pets/* ~/.codex/pets/

# 或者手动复制
# 将 pets/ysera/ 整个文件夹拖到 ~/.codex/pets/ 下
```

### 3. 启动 Codex

```bash
codex
```

进入 Codex 后，你就能看到新安装的宠物在终端里活动了。

---

## 目录结构

每个宠物都是一个独立文件夹，包含以下文件：

```
~/.codex/pets/<pet-id>/
├── pet.json          # 宠物配置（名称、描述、精灵图路径）
└── spritesheet.webp  # 宠物动画精灵图
```

示例 `pet.json`：

```json
{
  "id": "ysera",
  "displayName": "Ysera",
  "description": "A tiny green dream dragon companion pet inspired by Ysera, with purple wing fins and a moonlike horn crest.",
  "spritesheetPath": "spritesheet.webp"
}
```

## 添加自定义宠物

如果你想制作自己的宠物：

1. 在 `~/.codex/pets/` 下新建一个文件夹，名称作为宠物 ID
2. 放入 `pet.json` 和 `spritesheet.webp`
3. 重启 Codex 即可看到

欢迎通过 Pull Request 分享你创作的宠物！

## 许可证

MIT License
