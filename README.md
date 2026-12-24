# 风怒连击 · 增强萨满 ForeverAuras

《魔兽世界：无限》增强萨满光环组 **v33**。看角色周围的半弧就能分辨平砍和连击，红光提示乱舞触发或刷新，头顶雷电提示漩涡武器已满 5 层。

**[打开 v33 导入串](Enhancement-v33.txt)** · [纯文本](https://raw.githubusercontent.com/chenj209/Windfury-FA/main/Enhancement-v33.txt) · [下载 TXT](https://github.com/chenj209/Windfury-FA/releases/download/v33/Enhancement-v33.txt)

| ×4 · 四向半弧 | ×3 · 紫色三弧 | ×2 · 蓝色双弧 |
|:--:|:--:|:--:|
| ![四向风怒](screenshots/01-x4.jpg) | ![三向风怒](screenshots/02-x3.jpg) | ![左右风怒](screenshots/03-x2.jpg) |

## 安装

1. 安装并启用无限服的 [ForeverAuras](https://www.curseforge.com/wow/addons/foreverauras) 和 Ariq 的 [Extra Swings 原版](https://github.com/AriqqDev/ExtraSwings/releases/latest)。无需额外材质。
2. 打开上方导入串，复制以 `!WA:2!` 开头的整行。游戏内输入 `/fa`，点「导入」，粘贴并确认。光环组含自定义 Lua，导入时可查看代码。
3. 更新时选择已有的「增强萨满 · 风怒与暴击」组，避免同时启用两份。输入 `/reload` 重新载入，再用 `/exs test` 测试连击。

## 调整打击时机

在「风怒 · 武器与图腾」的自定义选项中，按武器挥动时机调整各档动画延迟。每档半弧同时亮起，向外扩散后淡出。

| 攻击次数 | 半弧位置 | 默认延迟 |
|---|---|---:|
| 平砍 | 上方，淡蓝 | 500 ms |
| ×2 | 左右，蓝色 | 600 ms |
| ×3 | 上方和左右，紫色 | 700 ms |
| ×4 | 上下左右，浅紫 | 800 ms |
| ×5 及以上 | 上下左右，亮白 | 800 ms |

连击次数来自 Extra Swings，包括平砍或风暴打击触发的风怒武器、风怒图腾，也可能包含装备带来的额外攻击。数字表示攻击次数，未必全部命中。本页均为无限服实战截图，实拍最高 ×4。

## 暴击和漩涡武器

| 平砍 | 上下红光 | 满层雷电 | ×3 叠加满层雷电 |
|:--:|:--:|:--:|:--:|
| ![平砍](screenshots/04-swing.jpg) | ![红光](screenshots/05-crit.jpg) | ![雷电](screenshots/06-maelstrom.jpg) | ![叠加](screenshots/07-combo.jpg) |

- **红光**通过乱舞的触发和刷新间接提示暴击，需要点出乱舞天赋，无法覆盖所有暴击。默认持续 600 ms，可单独调整。
- **雷电**在漩涡武器达到 5 层时亮起，层数消耗后消失。

若 Extra Swings 有数字但光环未出现，可输入 `/exs debug` 对照聊天框里的计数和 `[风怒 FA]` 记录。再次输入同一命令关闭调试。
