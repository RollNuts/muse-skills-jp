# muse-skills-jp

> **In English:** A curated collection of practical skills for Muse (Meta's personal AI agent), ready to use in Japanese. All 28 skills are hand-picked from public repositories, security-checked before inclusion (no data exfiltration, no credential handling), and actually used in day-to-day X posting, content creation, video production, and Obsidian note management. Each skill below links to its `SKILL.md`.

日本語でそのまま使える、Muse（Meta のパーソナルAIエージェント）向けスキル集です。
X運用・コンテンツ制作・動画づくり・ノート管理で実際に使っているものだけを厳選し、全28スキルを実践ワークフローと一緒に公開しています。

> スキルとは「Muse に渡す、プロの仕事マニュアル」。一度渡せば、毎回ゼロから指示しなくても同じ品質で仕事をしてくれます。

## 収録スキル

### 発信・文章

| スキル | 何ができるか |
|---|---|
| [content-engine](skills/content-engine/SKILL.md) | 1つのネタを X / note / ショート動画など各プラットフォーム向けに展開 |
| [social-media-manager](skills/social-media-manager/SKILL.md) | 投稿カレンダー設計とエンゲージメント運用 |
| [brand-voice](skills/brand-voice/SKILL.md) | 自分の文体・トーンを定義して、生成文の「らしさ」を固定 |
| [avoid-ai-writing](skills/avoid-ai-writing/SKILL.md) | AI特有の言い回しを検出して、人間の文章に寄せる本格ガイド |
| [humanizer-ja](skills/humanizer-ja/SKILL.md) | AIくさい日本語を人間が書いた文章に寄せる30パターンの書き換えガイド |
| [antislop-copywriting](skills/antislop-copywriting/SKILL.md) | AIっぽいコピー・文章パターンの検出と書き換えルール集 |
| [article-writing](skills/article-writing/SKILL.md) | 長文記事（X長文・note）の構成と執筆 |
| [growth-hacker](skills/growth-hacker/SKILL.md) | AARRRフレームワークと週次実験で発信を伸ばす |
| [personal-branding](skills/personal-branding/SKILL.md) | ポジショニングと発信の柱（3 pillars）を設計 |
| [x_post_fetch](skills/x_post_fetch/SKILL.md) | Xの投稿・スレッド・長文記事をリンクから読み取る（読み取りコネクタとセットで使用） |

### 制作

| スキル | 何ができるか |
|---|---|
| [infographic-designer](skills/infographic-designer/SKILL.md) | 図解・インフォグラフィックの設計 |
| [storyboard-artist](skills/storyboard-artist/SKILL.md) | 動画の絵コンテ（ショット設計） |
| [video-editor](skills/video-editor/SKILL.md) | カットの繋ぎ、J/Lカットなどの編集判断 |
| [video-pro](skills/video-pro/SKILL.md) | 動画制作の技術基準（音量 -14 LUFS など） |
| [audio-pro](skills/audio-pro/SKILL.md) | 音が小さい・途切れる問題の対策と音楽設計 |
| [ai-video-prompts](skills/ai-video-prompts/SKILL.md) | 動画生成プロンプトの型と実例集（本体のみ収録。プロンプト実例ファイル一式は出典 repo 参照） |
| [ai-image-prompting](skills/ai-image-prompting/SKILL.md) | 画像生成のプロンプト設計とキャラ一貫性の保ち方 |
| [viral-animation-prompting](skills/viral-animation-prompting/SKILL.md) | Canvas / SVG / Three.js 系アニメーションの型 |
| [hyperframes](skills/hyperframes/SKILL.md) | HTML/CSS/JS で組んでそのまま動画化するモーショングラフィックス |
| [remotion](skills/remotion/SKILL.md) | React ベースの動画量産とタイムライン制御 |
| [manim](skills/manim/SKILL.md) | 数式・図解・科学解説アニメーション |
| [motion-design](skills/motion-design/SKILL.md) | ディズニー12原則など、動きの演出ルール集 |
| [muse-video-prompt](skills/muse-video-prompt/SKILL.md) | Muse 内置動画の実戦ワークフロー：六段式プロンプト＋多段連結＋抽帧検証（失敗ケース集つき） |
| [animated-short-film](skills/animated-short-film/SKILL.md) | 短編アニメ映画の制作工程全体（企画・キャラシート・絵コンテ・生成・組み立て）の大型ワークフロー |
| [antislop-ui](skills/antislop-ui/SKILL.md) | AI臭いUIの典型パターンを潰すデザイン・レイアウト・モーションのルール集 |

### ノート・知識管理

| スキル | 何ができるか |
|---|---|
| [obsidian-markdown](skills/obsidian-markdown/SKILL.md) | Obsidian Flavored Markdown（wikilink・埋め込み・コールアウト・プロパティ）の正確な記法 |
| [obsidian-bases](skills/obsidian-bases/SKILL.md) | Obsidian Bases（.base ファイル）のビュー・フィルター・数式の設計 |
| [json-canvas](skills/json-canvas/SKILL.md) | JSON Canvas（.canvas ファイル）のノード・エッジ・グループの作成と編集 |

## 実践ワークフロー

- [フレームチェイニング動画術](workflows/frame-chaining-video.md) — 10秒生成を繋いで「ワンテイク風」の長尺動画を作る方法。前のクリップの最終フレームを次の開始フレームにし、画風ブロックを固定して、街や世界観のドリフトを抑える実践ノウハウ。
- [動画制作パイプライン](workflows/video-production-pipeline.md) — 生成AIとコードの使い分け、企画→Skill→エンジン→音ハメの4段階フロー、検品と制作ログの運用。

## 使い方

1. 使いたいスキルの `SKILL.md` を開く
2. 内容を確認する（**ここ大事**。下記のセキュリティ参照）
3. Muse とのチャットに内容を渡す／カスタムスキルとして保存する

## セキュリティについて

公開スキルは便利ですが、出所不明のものを無確認で使うのは危険です。
この repo のスキルは、公開前に全ファイルを通読し、以下が**含まれていないこと**を確認しています。

- 外部サーバーへのデータ送信・アップロードの指示
- 認証情報（トークン・パスワード・APIキー）を扱う指示
- 個人情報を収集・転送する指示

自分でスキルを取り込むときも、同じ確認をおすすめします。

## 出典とライセンス

- 収録スキルは [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) を中心に、複数の公開リポジトリから厳選・収録したもので、各スキルの著作権は原著者に帰属します（詳細は [NOTICE](NOTICE.md)）。
- `workflows/` 以下のオリジナルコンテンツは MIT ライセンスで公開します。

## 作者

RollNuts（[@Veripsa](https://x.com/Veripsa)）— 個人開発・投資・ちょっとした創作。
気に入ったらスターをもらえると励みになります。
