# LinguaLens — Chinese by camera and conversation

[中文](#中文)

LinguaLens is a Mandarin practice app for individual learners. Photograph an object to learn its Chinese name, pinyin, and meaning. Save the word for spaced review, or practice listening and speaking in a live conversation or a roleplay scenario. The app is built with React, TypeScript, and Vite.

## Try the app without a Gemini key

Use Node.js `^20.19.0 || >=22.12.0` with npm. From the repository root:

```bash
npm ci
npm run dev
```

1. Open [http://localhost:3000](http://localhost:3000) in a fresh browser profile. Choose **Register** and create a demo account with a made-up username and a password you do not use elsewhere.
2. Decline the camera request if it appears. The app opens in **Snap**, which can request camera access before you take a photo.
3. Open **Review** to see the empty review queue, then **Profile** to see your local profile. The learning curve is labeled as sample data.

This path does not use Gemini, a camera, or a microphone. The page still loads styles and fonts from external hosts. The account and learning progress live in this browser. They are not synced, and local accounts do not isolate learning data from one another within the same browser profile.

## Practice modes and data

| Mode | What it does | What leaves the browser |
| --- | --- | --- |
| **Snap** | Captures an image and proposes vocabulary. **Add to SRS Review** saves a review card locally. | On capture, a JPEG goes to the same-origin server, which sends it to Gemini for analysis. |
| **Live** | Starts a real-time practice session. It asks for microphone and camera access. | Microphone audio and, while video is enabled, JPEG frames can go to Gemini. Video starts enabled. |
| **Roleplay** | Starts a conversation in a chosen scenario. Coaching tips are scripted, not pronunciation scores. | Microphone audio can go to Gemini during a voice session. |
| **Review / Profile** | Shows the local review queue, XP, quests, and profile. | These views do not call Gemini. |

Use synthetic or non-sensitive material when testing AI features. Do not point a camera at people, private documents, or screens containing personal information.

## Project map and verification

| Entry | Purpose |
| --- | --- |
| [`index.tsx`](index.tsx), [`src/App.tsx`](src/App.tsx) | Start React and select the current mode or local account screen. |
| [`src/features/`](src/features/) | Snap, Live, roleplay, review, quests, profile, and local sign-in. |
| [`vite.config.ts`](vite.config.ts), [`server/geminiApi.ts`](server/geminiApi.ts) | Local API wiring and reusable server handler. |
| [`tests/`](tests/) | Local regression tests with mocked media, storage, and Gemini. |

```bash
npm run typecheck
npm test
npm run build
npm run preview
```

`preview` serves a build without a Gemini API. The test suite covers cleanup after exit or errors, late permission and connection results, repeated starts, and pausing media. It does not use real devices or paid calls. Before a release, check desktop and mobile layouts and media indicators in a real browser. Exercise denial, connection failure, exit while connecting, and pause/resume separately.

## Server integration

The development API mounts `/api/gemini/snap` and `/api/gemini/live-token` at the exact loopback origin `http://localhost:3000`. For AI features, supply `GEMINI_API_KEY` only to the server process. Vite does not load environment files in this setup. Never put a permanent key in a `VITE_` variable. The handler does not log or persist keys or issued tokens.

Snap forwards bounded JPEGs using a fixed prompt and model. Live and Roleplay use short-lived Gemini tokens limited to one connection, a 60-second connection window, and a 10-minute lifetime. See [Google's ephemeral-token documentation](https://ai.google.dev/gemini-api/docs/live-api/ephemeral-tokens). The pinned SDK uses `v1alpha`; local types and mocks do not establish current upstream compatibility.

For public hosting, the static build is not a complete backend. Mount `createGeminiHandler` behind the same origin and provide `getClient` and server-verified `authorize` logic for identity, origin/CSRF checks, and per-user quotas. The handler denies requests by default. Do not use browser-local sign-in or `authorizeLocalDev` as public API authorization. See [SECURITY.md](SECURITY.md).

## 中文

[English](#lingualens--chinese-by-camera-and-conversation)

LinguaLens 面向自学中文的人。用相机拍一个物品，可以查中文名称、拼音和释义，再把词存进间隔复习队列。也可以用实时对话和角色扮演练习听说。

**不使用 Gemini 密钥也可以试用界面。** 安装 Node.js `^20.19.0 || >=22.12.0`，在仓库根目录运行 `npm ci` 和 `npm run dev`。打开 [http://localhost:3000](http://localhost:3000)，用全新的浏览器配置和虚构账号注册。进入 **Snap** 时可以拒绝相机权限，然后打开 **Review** 看空队列，打开 **Profile** 看标有样例数据的学习曲线。账号和学习记录只存当前浏览器，不会同步；同一浏览器内，不同账号的学习记录尚未隔离。页面仍会从外部加载样式和字体。

**使用 AI 前先确认数据去向。** Snap 会把捕获的 JPEG 通过服务端发送给 Gemini。Live 会请求相机和麦克风权限；视频默认打开，可能连同音频发送画面。角色扮演的语音会话也会向 Gemini 发送音频。请勿使用真实学员信息、私人照片或录音。永久密钥只放服务端；静态预览没有 API，本地登录不能作为生产鉴权。

维护时运行 `npm run typecheck`、`npm test`、`npm run build`。本地测试使用模拟设备和 Gemini 客户端，不代表真实浏览器、相机或模型已经验收。

## License and related projects

[MIT License](LICENSE) · [Chinese Mission](https://github.com/shengdabai/chinese-mission) · [HSK Prep Platform](https://github.com/shengdabai/hsk-prep-platform) · [More projects](https://github.com/shengdabai)
