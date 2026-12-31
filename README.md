# NekoMoteAssets-AI-Moe

这是为 [NekoMote](https://github.com/Chocola-X/NekoMote) 制作的实验性动态立绘资产包。包里有 **9 位 AI 娘，每位一套全身造型，另附 9 张静态背景**。角色会播放待机动画、跟随指针改变视线，并在点击不同部位时做出动作。没有语音或对话，播放时无需连接 AI 服务。

<img width="1920" height="1080" alt="AI-Moe-showcase" src="https://github.com/user-attachments/assets/61d9982e-f532-485d-89e5-83a51ec64207" />


这个实验想回答两个问题。

- **引擎能做到什么？** 直接按 NekoMote 的模型格式制作全身立绘，看看它如何处理表情、发丝和衣物的摆动、图层遮挡，以及随身体移动的触摸区域。
- **Agent 能把一张设定图做成怎样的动态立绘？** 从参考图出发，让 Agent 借助图像生成和脚本补图、拆层、制作变形网格与动作，再结合人的试玩反馈反复修正。

## 快速预览

先按 [NekoMote 播放器说明](https://github.com/Chocola-X/NekoMote/blob/master/docs/native-player.md) 安装或构建播放器。本包使用 v2 会话格式，需要支持触摸区域跟随图层的引擎版本（[3fd470f](https://github.com/Chocola-X/NekoMote/commit/3fd470f) 或后续兼容版本）。**NekoMote v0.7.4 无法加载本包。**

在本仓库根目录运行以下命令，预览 Kimi 和星空观测台。若播放器未加入 PATH，请将 `nekomote_player` 换成可执行文件的路径。

```bash
nekomote_player --assets ./assets --character Kimi/nocturne --background-name kimi --fit --mute --no-save
```

使用桌面壁纸插件时，将资产目录指向本仓库内的 **`assets/`**。可以把整个目录复制到其他位置，保留内部结构即可。

## 角色和背景

播放器中按 `1`–`9` 选人，或按 `Tab` 切换到下一位。角色 ID 区分大小写。表中背景仅为推荐搭配，换人时会保留当前背景。按 `B` 或 `N` 切换到下一张背景，按 `C` 清空背景，按 `F` 恢复全身显示，按 `Esc` 退出。

| 数字键 | 角色 | --character | 推荐背景 | --background-name |
| --- | --- | --- | --- | --- |
| 1 | ChatGPT · 霜月礼服 | `ChatGPT/frost` | 月下露台 | `chatgpt` |
| 2 | Claude · 向日葵礼服 | `Claude/sunflower` | 暖阳花房 | `claude` |
| 3 | DeepSeek · 潮汐女仆装 | `DeepSeek/tide` | 深海庭院 | `deepseek` |
| 4 | GLM · 哥特女仆装 | `GLM/gothic` | 月夜长厅 | `glm` |
| 5 | Gemini · 双星装 | `Gemini/twin-stars` | 星夜花园 | `gemini` |
| 6 | Grok · 绯月礼服 | `Grok/crimson` | 绯月城堡 | `grok` |
| 7 | Kimi · 夜曲礼服 | `Kimi/nocturne` | 星空观测台 | `kimi` |
| 8 | MiniMax · 校园格裙 | `MiniMax/campus` | 午后校园 | `minimax` |
| 9 | Qwen · 紫藤长裙 | `Qwen/wisteria` | 紫藤水榭 | `qwen` |

每位角色都有头部、眼部、脸部、胸前和下身五个触摸区域。ChatGPT 配置了 8 条触摸反应，其余角色各有 9 条。想观察点击范围，可以在预览命令末尾加上 `--show-touch-regions`。试着在角色转头时点击眼睛附近，观察区域是否跟着脸移动，以及动作结束后如何回到待机。

## 从设定图到动态立绘

这九套模型直接为 NekoMote 制作，没有从 Live2D 或 E-mote 模型转换。制作时由人提供角色设定图、提出动作要求并试玩验收。Agent 使用图像生成工具补齐被遮挡的素材，编写脚本清理纹理、安排图层和网格，配置表情、待机与触摸动作，再根据渲染截图和试玩反馈调整。

静止时看起来完整的立绘，动起来才容易暴露问题。制作过程中有几处反复修改。

- **脸部和表情**需要对照原稿检查。有些设定图略微侧头。把角色调整为直立姿势时，需要重新核对双眼高度、眼形和嘴部开合。Kimi 的眼睛就是在对照原稿后重新调整的。
- **头发和衣物**需要分层补绘。胸前的发丝拆出来以后，还要补画下面的衣服，否则发丝摆开时会露出另一绺静止的头发。带裙摆的造型还要处理前裙片、腿和后裙片的遮挡，补齐双腿后方原本看不到的布料。
- **关节和活动范围**需要在运动中检查。大幅动作曾暴露出脖子拉长、手臂接缝和耳朵根部裁切线。修正时调整了图层重叠范围和关节位置，也缩小了部分手臂动作。Gemini 的猫耳分界线移到了更靠近耳根的位置。

这次实验能复现的是成品的播放和交互。仓库只提供运行所需的资产，未收录原始设定图、制作脚本和中间文件。想尝试制作自己的角色，可以参考 [模型制作指南](https://github.com/Chocola-X/NekoMote/blob/master/docs/model-authoring.md) 和 [资产格式说明](https://github.com/Chocola-X/NekoMote/blob/master/docs/asset-format.md)。

## 资产组织

- [角色目录](assets/characters/)按角色和服装分组。每套造型包含模型 `model.nkm`、纹理目录 `textures/`、交互与动作配置 `session.nks.json` 和排序文件 `meta.json`。ChatGPT 保留了制作时的内部模型名 `luna-frost`，播放器仍使用 `ChatGPT/frost`。
- [服装名称](assets/characters/characters.json)和[背景名称](assets/backgrounds/background.json)提供简体中文、繁体中文、日文和英文文本。
- [星光齿轮](assets/icons/toggle.png)是控制面板的开关图标。

## 局限与反馈

单张设定图没有提供被遮挡部位的完整设计，这些细节由制作时推测补绘。放大查看或动作幅度较大时，仍可能看到接缝、残影或局部变形。欢迎在 Issue 中附上角色 ID、触发部位、复现步骤、截图或短视频，以及所用的 NekoMote 版本和渲染后端。

这些角色是非官方拟人化创作，与名称所对应的产品或品牌没有官方关联。
