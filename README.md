# Codex 桌宠

四款 Q 版动画桌宠。每款都有九组动作和十六向环顾。

| 桌宠 | 动作 |
| --- | --- |
| [久远寺有珠（Q 版）](pets/alice-kuonji) | 工作时托腮思考，等待时召来罗宾，检查结果时展开午睡之镜 |
| [苍崎青子（Q 版）](pets/aoko-aozaki) | 抱臂思考，三种魔弹分别出现在等待、失败和跳跃时 |
| [古手羽入（Q 版）](pets/hanyu-furude) | 垂头叹气、托腮思考、歪头递奶油泡芙 |
| [王学霸（Q 版）](pets/wang-xueba) | 扶着纸盒锤待机、托腮思考、举起奖状 |

## 动画预览

| 久远寺有珠 · 罗宾与午睡之镜 | 苍崎青子 · 三种魔弹 |
| --- | --- |
| ![有珠托腮思考、召来罗宾和展开午睡之镜](previews/alice.gif) | ![青子的魔弹](previews/aoko.gif) |
| **古手羽入** | **王学霸** |
| ![羽入递泡芙](previews/hanyu.gif) | ![王学霸扶锤、托腮和举奖状](previews/wang-xueba.gif) |

有珠的预览放慢了速度，方便看清罗宾从羽毛化形、镜面映出月下洋馆的过程。这两段是为桌宠设计的演出。实际播放速度由客户端决定。

## 安装到 Codex 桌面端

1. 下载或克隆此仓库，从 `pets` 目录中找到喜欢的桌宠。
2. 把该桌宠的整个文件夹复制到 `%USERPROFILE%\.codex\pets`。如果设置了 `CODEX_HOME`，请复制到该目录下的 `pets`。
3. 打开 Codex 的宠物设置，刷新列表并选中桌宠。每个文件夹内的 `pet.json` 和 `spritesheet.webp` 需放在一起。

升级有珠时，先把旧的 `alice-kuonji-original` 和 `alice-kuonji-round` 移到宠物目录外，再安装 `alice-kuonji`，列表里就只显示新版。

图集是 1536 × 2288 的无损 WebP，使用 Codex 的 v2 格式。[图集与安装包格式](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md) · [Pets 使用指南](https://learn.chatgpt.com/docs/pets)
