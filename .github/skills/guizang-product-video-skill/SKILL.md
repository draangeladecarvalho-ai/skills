---
name: guizang-product-video-skill
license: "AGPL-3.0; CodePilot fallback assets: BUSL-1.1 (see README.md)"
description: 制作代码驱动的软件产品宣传片和版本更新片（product promo、release notes video、changelog promo）。从真实功能和产品设计出发定方向，用真实组件、GSAP/Three.js 动效、原创配乐和动作音效完成影片，每支片子的视觉手法都从产品本身推导，不套模板。
---

# 归藏 product video skill

用真实组件讲清楚一个软件产品或一次更新，让画面、文案和声音一起推进。

## 交付流程

1. 先确认范围、发布渠道、时长、画幅、语言、风格和是否允许外部链接。
2. 读取产品仓库和设计语言，固定仓库、分支、工具链与依赖版本。
3. 调查真实功能和发布状态，只记录可追溯、可验证的主张。
4. 提炼产品气质，提供三个方向并选择一个，生成 `DIRECTION.md`。
5. 将真实组件接入独立视频工程，逐镜头使用 GSAP/Three.js/浏览器交互搭建。
6. 用镜头边界、原创配乐、独立动作音效和旁白混出完整声音。
7. 导出草稿和最终 MP4，审查静帧、转场、信息密度、语义、字幕和听感，再交付。

## 初始化与环境

首次运行前确认风格。支持的风格：`repo`、`default`、`hybrid`。

```sh
python3 <skill-dir>/scripts/init_project.py --output <video-dir> --style repo --repo <repo-dir>
python3 <skill-dir>/scripts/check_environment.py --project <video-dir> --engine browser
```

缺少依赖时加载 `references/onboarding.md`，补装后复查。

## 起步工程

起步工程只用于验证链路，不是成片模板：真实组件挂载、时间轴、截图、浏览器渲染和 MP4 编码。

```sh
cd <video-dir>
npm run build
node stills.mjs evidence/stills 1.5 5 8.5
node render.mjs --from 4 --to 7 --output renders/draft.mp4
node render.mjs --silent-demo --output renders/technical-demo.mp4
```

正式导出：

```sh
python3 <skill-dir>/scripts/mix_audio.py plan.json
node render.mjs --audio assets/master.wav --output renders/final.mp4
python3 <skill-dir>/scripts/check_delivery.py plan.json --video renders/final.mp4 --mix-report evidence/audio-mix.json
```

## 硬约束

- 至少一项可追溯的正式功能主张；记录来源、发布状态和验证证据。
- 正式片必须在独立工程中保留 `DIRECTION.md`，解释方向、专属视觉手法、画面规范和镜头表。
- 优先使用真实组件、原有设计语言和原界面状态；不要套用统一模板。
- 不改动产品仓库源码；适配、展示依赖和构建配置放在视频工程。
- 产品界面正文成片内通常应保持足够可读性；默认不低于建议的 1080p 22px 水平。
- 首帧就是完整画面，不要把占位加载页或空白环境当缩略图。
- 默认包含配乐和动作音效；只有明确要求静音时才例外，并记录原因。
- 素材保留来源和许可；未验证的视觉或数字主张不得作为事实陈述。
- 自动交付检查只验证结构和文件一致性，不能替代视觉、语义和听感审查。

## License and Safety

- Skill 主许可证为 AGPL-3.0；部分 fallback/asset 授权另见 `COMMERCIAL_LICENSING.md` 和相关 SOURCE 文件。
- Commercial use requires review of the repository's separate commercial licensing terms.
- Avoid misleading claims, fabricated UI capabilities, impersonation, and unlicensed third-party brand assets.
- Keep generated media and source repositories private if they contain unpublished or sensitive product features.
