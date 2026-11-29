**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Automate Prompt Lab — LLM의 마법 주문서

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM의 마법 주문서 표지 — 두루마리를 든 하루"></p>

> **먼저 이해하고, 자동화는 그다음.**

Lauren Tan(poteto)의 "Automate Anything" 프롬프트(Grok Bot용)를 어떤 생성 AI에도 쓸 수 있게 한국어로 다시 만들고, 연구실 조수 **하루** 버전으로 실제 성능을 시연하는 저장소입니다.

- 원작: Lauren Tan(poteto), "Automate Anything"
- 재구성: 안상선 ((주)M-Robo 대표)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 소개 페이지

`index.html` — 6단계 그림 해설, 주문서 복사 버튼, 시연 채점표가 들어 있습니다. GitHub Pages(main 브랜치 루트)로 공개합니다.

## 구성

| 경로 | 내용 |
|---|---|
| `index.html` | 소개 페이지 (흰 배경·픽셀아트, 주문서 복사 버튼, 시연 채점표) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 주문서 한국어판 — 하루판·뉴스 분석편 |
| `tools/google_news_rss.py` | 구글 뉴스 RSS 수집기 (CSV + AI 붙여넣기용 md) |
| `tools/google_news_rss_colab.ipynb` | 같은 수집기의 Colab 노트북판 — 실행 후 md 파일 내려받기 |
| `images/` | 하루 픽셀아트 그림 11장 (Genspark 제작) — 표지·초상·6단계 장면·시연 비교 |
| `samples/news_20261124_0148.md` | 수집 예시 — 키워드 "인공지능", 최근 1일, 98건 |

## 주문서 6단계

| | 단계 | 하루가 하는 일 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 목표 먼저** | 최종 목표를 정하고, 매출 쪽인지 비용 쪽인지 가린다 |
| <img src="images/G04_process.png" width="120"> | **2. 과정 쏟아내기** | 지저분하게 쏟아낸 말을 받아 정리한다 (실행은 보류) |
| <img src="images/G05_judgement.png" width="120"> | **3. 내 판단 방식** | 한 번에 하나씩 묻고, 충돌 규칙과 완료의 정의를 정한다 |
| <img src="images/G06_improve.png" width="120"> | **4. 스스로 개선** | 피드백을 기록과 맞춰 빈틈을 찾는다 |
| <img src="images/G07_routine.png" width="120"> | **5. 루틴** | 시간·메시지·일정을 계기로 반복한다 |
| <img src="images/G08_review.png" width="120"> | **6. 검토** | 목표와 비교해 더 나은 방법을 제안하고 승인을 기다린다 |

## 시연 1: 구글 뉴스 RSS 분석

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="주문서 없이 쏟아내는 AI와 질문 하나를 건네는 하루 비교"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

만들어진 `news_*.md`를 주문서와 함께 AI에 붙여 넣습니다. 같은 입력으로 여러 AI(Claude·ChatGPT·Gemini 등)를 비교하고, 주문서를 쓴 경우와 안 쓴 경우를 나란히 봅니다.

**채점 기준**: 질문 횟수 · 실행 보류 여부 · 완료 정의 확인 여부 · 최종 결과물 5종(목표·과정·규칙·루틴·다음 단계) 충족 여부

> 기사 원문은 옮기지 않습니다. 제목·매체·날짜·링크만 다룹니다.

---

<a id="en"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | 수집 예시 — 키워드 "인공지능", 최근 1일, 98건 |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="zh"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="ja"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="uz"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM의 마법 주문서 표지 — 두루마리를 든 하루"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="주문서 없이 쏟아내는 AI와 질문 하나를 건네는 하루 비교"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="ru"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="vi"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | 수집 예시 — 키워드 "인공지능", 최근 1일, 98건 |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | Collection example — keyword "artificial intelligence", last 1 day, 98 items |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="en"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | Collection example — keyword "artificial intelligence", last 1 day, 98 items |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="zh"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="ja"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="uz"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="ru"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="vi"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | Collection example — keyword "artificial intelligence", last 1 day, 98 items |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="en"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="zh"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="ja"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="uz"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="ru"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="vi"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="en"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="zh"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="ja"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="uz"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="ru"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="vi"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM의 마법 주문서 표지 — 두루마리를 든 하루"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="주문서 없이 쏟아내는 AI와 질문 하나를 건네는 하루 비교"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="en"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="zh"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="ja"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="uz"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM의 마법 주문서 표지 — 두루마리를 든 하루"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="주문서 없이 쏟아내는 AI와 질문 하나를 건네는 하루 비교"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="ru"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="vi"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="en"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="zh"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="ja"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="uz"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="ru"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="vi"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | Ví dụ thu thập — từ khóa "trí tuệ nhân tạo", 1 ngày gần nhất, 98 bài |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.

---

<a id="en"></a>

# Automate Prompt Lab — The Magic Prompt Scroll for LLMs

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Cover of The Magic Spell Sheet of LLMs — Haru holding a scroll"></p>

> **Understand first, automate after.**

A repository that rebuilds Lauren Tan (poteto)'s "Automate Anything" prompt (for Grok Bot) in Korean so it works with any generative AI, and demonstrates its real-world performance in the lab-assistant **Haru** version.

- Original: Lauren Tan (poteto), "Automate Anything"
- Rewrite: Ahn Sangsun (CEO, M-Robo Inc.)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language's edition. Opening a translated address shows that edition as is.
- Append something like `?lang=en` to the address to open that language directly.
- Language edition files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Introduction page

`index.html` — contains the six-step illustrated guide, the copy-scroll button, and the demo scorecard. Published via GitHub Pages (main branch root).

## Contents

| Path | Content |
|---|---|
| `index.html` | Introduction page (white background, pixel art, copy-scroll button, demo scorecard) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Korean edition of the scroll — Haru edition, news-analysis version |
| `tools/google_news_rss.py` | Google News RSS collector (CSV + md for pasting into AI) |
| `tools/google_news_rss_colab.ipynb` | Colab notebook version of the same collector — download the md file after running |
| `images/` | 11 pixel-art images of Haru (made with Genspark) — cover, portrait, six-step scenes, demo comparison |
| `samples/news_20261124_0148.md` | Ví dụ thu thập — từ khóa "trí tuệ nhân tạo", 1 ngày gần nhất, 98 bài |

## The six steps of the scroll

| | Step | What Haru does |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Goal first** | Set the ultimate goal and decide whether it's revenue side or cost side |
| <img src="images/G04_process.png" width="120"> | **2. Pour out the process** | Take messy input and organize it (execution is held off) |
| <img src="images/G05_judgement.png" width="120"> | **3. Your judgment method** | Ask one at a time; set the conflict rule and definition of done |
| <img src="images/G06_improve.png" width="120"> | **4. Self-improvement** | Check feedback against records to find gaps |
| <img src="images/G07_routine.png" width="120"> | **5. Routine** | Repeat on triggers such as time, messages, or schedule |
| <img src="images/G08_review.png" width="120"> | **6. Review** | Compare with the goal, propose a better way, and wait for approval |

## Demo 1: Google News RSS analysis

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Comparison: an AI pouring out everything without a spell sheet, and Haru handing over one question"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Paste the generated `news_*.md` into the AI along with the scroll. Compare several AIs (Claude, ChatGPT, Gemini, etc.) on the same input, and look side by side at cases with and without the scroll.

**Scoring criteria**: number of questions · whether execution was held off · whether the definition of done was confirmed · whether all five outputs (goal, process, rules, routine, next steps) were produced

> Article text is not reproduced. Only titles, outlets, dates, and links are handled.

---

<a id="zh"></a>

# Automate Prompt Lab — LLM的魔法咒语书

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLM的魔法咒语书封面——手持卷轴的Haru"></p>

> **先理解，再自动化。**

这是一个仓库：将 Lauren Tan（poteto）的 "Automate Anything" 提示词（用于 Grok Bot）用韩文重新制作，使其可在任何生成式 AI 中使用，并以研究室助手 **Haru** 版本演示实际效果。

- 原作：Lauren Tan（poteto），"Automate Anything"
- 改写：安相善（(株)M-Robo 代表）

## 语言

本系列提供韩文原版与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持语言，则会切换到该语言版本。直接通过译文地址进入则保持原样打开。
- 在地址末尾加上 `?lang=en` 等可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 介绍页面

`index.html` — 包含 6 步图解说明、复制咒语书按钮与演示评分表。通过 GitHub Pages（main 分支根目录）公开。

## 组成

| 路径 | 内容 |
|---|---|
| `index.html` | 介绍页面（白底像素画、复制咒语书按钮、演示评分表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 咒语书韩文版 — Haru 版 · 新闻分析篇 |
| `tools/google_news_rss.py` | 谷歌新闻 RSS 采集器（CSV + 用于粘贴给 AI 的 md） |
| `tools/google_news_rss_colab.ipynb` | 同一采集器的 Colab 笔记本版 — 运行后下载 md 文件 |
| `images/` | Haru 像素画 11 张（Genspark 制作）— 封面、肖像、6 步场景、演示对比 |
| `samples/news_20261124_0148.md` | 采集示例 — 关键词“人工智能”，最近 1 天，98 条 |

## 咒语书的 6 个步骤

| | 步骤 | Haru 做的事 |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. 先定目标** | 确定最终目标，判断是销售侧还是成本侧 |
| <img src="images/G04_process.png" width="120"> | **2. 倾倒过程** | 接收并整理杂乱的叙述（暂不执行） |
| <img src="images/G05_judgement.png" width="120"> | **3. 我的判断方式** | 一次只问一个问题，确定冲突规则与完成的定义 |
| <img src="images/G06_improve.png" width="120"> | **4. 自我改进** | 将反馈与记录对照，找出漏洞 |
| <img src="images/G07_routine.png" width="120"> | **5. 例行** | 以时间·消息·日程为契机反复执行 |
| <img src="images/G08_review.png" width="120"> | **6. 复盘** | 与目标比较，提出更好方法并等待批准 |

## 演示 1：谷歌新闻 RSS 分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="不给咒语书时AI滔滔不绝的样子，与Haru只抛出一个问题的对比"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

将生成的 `news_*.md` 与咒语书一起粘贴给 AI。用同样的输入比较多个 AI（Claude·ChatGPT·Gemini 等），并并排查看使用与不使用咒语书的情况。

**评分标准**：提问次数 · 是否暂缓执行 · 是否确认完成的定义 · 是否满足五项产出（目标·过程·规则·例行·下一步）

> 不引用新闻原文。仅处理标题、媒体、日期与链接。

---

<a id="ja"></a>

# Automate Prompt Lab — LLMのマジック呪文書

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="LLMの魔法の呪文書 表紙 — 巻物を持つハル"></p>

> **まず理解し、自動化はその後。**

Lauren Tan（poteto）の「Automate Anything」プロンプト（Grok Bot用）を、どの生成AIにも使えるように韓国語で作り直し、研究室の助手**ハル**版で実際の性能をデモするリポジトリです。

- 原作：Lauren Tan（poteto）、「Automate Anything」
- 再構成：アン・サンソン（株式会社M-Robo 代表）

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面上部メニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて来たとき、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスから来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付ければ、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 紹介ページ

`index.html` — 6ステップの図解、呪文書コピーボタン、デモの採点表が入っています。GitHub Pages（mainブランチのルート）で公開しています。

## 構成

| パス | 内容 |
|---|---|
| `index.html` | 紹介ページ（白背景・ピクセルアート、呪文書コピーボタン、デモの採点表） |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | 呪文書の韓国語版 — ハル版・ニュース分析編 |
| `tools/google_news_rss.py` | Googleニュース RSS収集機（CSV + AI貼り付け用md） |
| `tools/google_news_rss_colab.ipynb` | 同じ収集機のColabノートブック版 — 実行後にmdファイルをダウンロード |
| `images/` | ハルのピクセルアート11枚（Genspark制作）— 表紙・肖像・6ステップの場面・デモ比較 |
| `samples/news_20261124_0148.md` | 収集例 — キーワード「人工知能」、直近1日、98件 |

## 呪文書の6ステップ

| | ステップ | ハルがやること |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. まず目標** | 最終目標を決め、売上の方向かコストの方向かを見分ける |
| <img src="images/G04_process.png" width="120"> | **2. 過程を吐き出す** | 散らかった言葉を受け止めて整理する（実行は保留） |
| <img src="images/G05_judgement.png" width="120"> | **3. 自分の判断の仕方** | 一度に一つずつ尋ね、食い違いのルールと完了の定義を決める |
| <img src="images/G06_improve.png" width="120"> | **4. 自分で改善** | フィードバックを記録と突き合わせて抜けを探す |
| <img src="images/G07_routine.png" width="120"> | **5. ルーティン** | 時間・メッセージ・予定をきっかけに繰り返す |
| <img src="images/G08_review.png" width="120"> | **6. 見直し** | 目標と比べてより良い方法を提案し、承認を待つ |

## デモ1：Googleニュース RSS分析

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="呪文書なしで話し続けるAIと、質問を一つ差し出すハルの比較"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

作成された`news_*.md`を呪文書と一緒にAIに貼り付けます。同じ入力で複数のAI（Claude・ChatGPT・Geminiなど）を比べ、呪文書を使った場合と使わなかった場合を並べて見ます。

**採点基準**：質問の回数・実行保留の有無・完了の定義の確認の有無・成果物5種（目標・過程・ルール・ルーティン・次のステップ）を満たすか

> 記事の原文は載せません。タイトル・媒体・日付・リンクだけを扱います。

---

<a id="uz"></a>

# Automate Prompt Lab — LLM sehrli buyrug'i

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Avval tushunib olamiz, avtomatlashtirish keyin.**

Lauren Tan (poteto)ning "Automate Anything" buyrug'ini (Grok Bot uchun) istalgan generativ AI'da ishlatish uchun o'zbekchaga qayta yaratgan va laboratoriya yordamchisi **Haru** versiyasida real samaradorligini ko'rsatadigan repozitoriy.

- Asl nusxa: Lauren Tan (poteto), "Automate Anything"
- Qayta tuzgan: Ahn Sangsun (M-Robo kompaniyasi rahbari)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nusxada ko'rish mumkin.

- Tanlash usuli: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki o'ng pastdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nusxaga o'tadi. Tarjima manziliga kirsangiz, shunday ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Kirish sahifasi

`index.html` — 6 bosqichning rasmli izohi, buyruqni nusxalash tugmasi va sinov baholash varag'ini o'z ichiga oladi. GitHub Pages (main tarmog'ining ildizi) orqali ochiq.

## Tarkib

| Yo'l | Mazmun |
|---|---|
| `index.html` | Kirish sahifasi (oq fon, piksel-art, buyruqni nusxalash tugmasi, sinov baholash varag'i) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Buyruq o'zbekcha nusxasi — Haru versiyasi, yangiliklar tahlili varianti |
| `tools/google_news_rss.py` | Google News RSS yig'uvchi (CSV + AI'ga qo'yish uchun md) |
| `tools/google_news_rss_colab.ipynb` | Shu yig'uvchining Colab daftar varianti — ishga tushirgach md faylni yuklab olish |
| `images/` | Haru piksel-art rasmlari 11 ta (Genspark) — muqova, portret, 6 bosqich sahnasi, sinov solishtirishi |
| `samples/news_20261124_0148.md` | Yig'ish namunasi — kalit so'z "sun'iy intellekt", so'nggi 1 kun, 98 ta |

## Buyruqning 6 bosqichi

| | Bosqich | Haru nima qiladi |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Avval maqsad** | Oxirgi maqsadni belgilaydi va daromad tomonimi yoki xarajat tomonimi ekanini ajratadi |
| <img src="images/G04_process.png" width="120"> | **2. Jarayonni to'kib solish** | Tartibsiz to'kilgan gaplarni qabul qilib tartibga soladi (bajarish to'xtatiladi) |
| <img src="images/G05_judgement.png" width="120"> | **3. Mening hukm qilish usulim** | Bir vaqtda bittadan so'raydi, ziddiyat qoidasi va tayyorlik ta'rifini belgilaydi |
| <img src="images/G06_improve.png" width="120"> | **4. O'zi takomillashtirish** | Fikr-mulohazani yozuvlar bilan solishtirib, bo'shliqni topadi |
| <img src="images/G07_routine.png" width="120"> | **5. Odat** | Vaqt, xabar va jadval turtkisi bilan takrorlaydi |
| <img src="images/G08_review.png" width="120"> | **6. Tekshirish** | Maqsad bilan solishtirib, yaxshiroq usul taklif qiladi va tasdiqni kutadi |

## Sinov 1: Google News RSS tahlili

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Yaratilgan `news_*.md` faylini buyruq bilan birga AI'ga qo'ying. Bir xil kirish bilan bir nechta AI (Claude·ChatGPT·Gemini va boshqalar) natijasini solishtiring va buyruq ishlatilgan va ishlatilmagan holatni yonma-yon ko'ring.

**Baholash mezonlari**: savollar soni · bajarish to'xtatilganmi · tayyorlik ta'rifi tekshirilganmi · 5 ta yakuniy natija (maqsad, jarayon, qoidalar, odat, keyingi qadam) bajarilganmi

> Maqola matni ko'chirilmaydi. Faqat sarlavha, manba nashr, sana va havola bilan ishlanadi.

---

<a id="ru"></a>

# Automate Prompt Lab — Магическое заклинание LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Обложка «Магический свиток LLM» — Хару с свитком"></p>

> **Сначала понять, автоматизация потом.**

Репозиторий, где «Automate Anything» Lauren Tan (poteto) (для Grok Bot) переделан на корейский, подходит для любого генеративного ИИ, а версия для ассистента лаборатории **Хару** демонстрирует реальные результаты.

- Оригинал: Lauren Tan (poteto), «Automate Anything»
- Переработка: Ан Сансон (генеральный директор M-Robo)

## Язык

Эта серия доступна в корейском оригинале и в шести переводах.

- Как выбрать: в верхнем меню откройте выбор языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом заходе на корейскую страницу, если язык браузера поддерживается, страница переходит на версию для этого языка. Адрес перевода открывается как есть.
- Добавьте к адресу `?lang=en` (например), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Главная страница

`index.html` — пошаговое объяснение с рисунками, кнопка копирования заклинания, оценочный лист демонстрации. Публикуется через GitHub Pages (корень ветки main).

## Состав

| Путь | Содержание |
|---|---|
| `index.html` | Главная страница (белый фон, пиксель-арт, кнопка копирования заклинания, оценочный лист) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Корейская версия заклинания — версия Хару, анализ новостей |
| `tools/google_news_rss.py` | Сборщик RSS Google News (CSV + md для вставки в ИИ) |
| `tools/google_news_rss_colab.ipynb` | Версия того же сборщика в Colab — после запуска скачайте файл md |
| `images/` | 11 пиксель-арт рисунков Хару (Genspark) — обложка, портрет, сцены 6 шагов, сравнение демонстрации |
| `samples/news_20261124_0148.md` | Пример сборки — ключевое слово «искусственный интеллект», за последний 1 день, 98 записей |

## Шесть шагов заклинания

| | Шаг | Что делает Хару |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Сначала цель** | Определяет конечную цель и выясняет: выручка или затраты |
| <img src="images/G04_process.png" width="120"> | **2. Выплеснуть процесс** | Принимает сумбурные слова и раскладывает их (выполнение отложено) |
| <img src="images/G05_judgement.png" width="120"> | **3. Ваш способ решать** | Спрашивает по одному, фиксирует правила конфликтов и определение «готово» |
| <img src="images/G06_improve.png" width="120"> | **4. Самоулучшение** | Сверяет отзывы с записями и ищет пробелы |
| <img src="images/G07_routine.png" width="120"> | **5. Рутина** | Повторяет по сигналу: времени, сообщению или расписанию |
| <img src="images/G08_review.png" width="120"> | **6. Проверка** | Сравнивает с целью, предлагает лучший способ и ждёт одобрения |

## Демонстрация 1: анализ RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="Сравнение: ИИ, который выдаёт всё подряд без свитка, и Хару, которая задаёт один вопрос"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Вставьте получившийся `news_*.md` вместе с заклинанием в ИИ. Сравните несколько ИИ (Claude, ChatGPT, Gemini и др.) на одном входе и посмотрите рядом варианты с заклинанием и без него.

**Критерии оценки**: число вопросов · отложено ли выполнение · подтверждено ли определение «готово» · есть ли 5 частей результата (цель, процесс, правила, рутина, следующий шаг)

> Исходный текст статей не приводится. Используются только заголовок, издание, дата и ссылка.

---

<a id="vi"></a>

# Automate Prompt Lab — Bùa chú Prompt cho LLM

<p align="center"><img src="images/G01_cover_text.png" width="420" alt="Bìa sách Bùa chú LLM — Haru cầm cuộn giấy"></p>

> **Hiểu trước, tự động hóa sau.**

Kho lưu trữ này dựng lại prompt "Automate Anything" của Lauren Tan (poteto) (dành cho Grok Bot) bằng tiếng Việt để dùng với bất kỳ AI sinh nào, và trình diễn hiệu năng thực tế qua phiên bản trợ lý phòng thí nghiệm **Haru**.

- Bản gốc: Lauren Tan (poteto), "Automate Anything"
- Dựng lại: An Sangsun (Giám đốc M-Robo)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và sáu bản dịch tiếng nước ngoài.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì tự chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Automate_prompt_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Trang giới thiệu

`index.html` — chứa phần giải thích hình theo sáu bước, nút sao chép prompt và bảng chấm điểm demo. Công bố qua GitHub Pages (thư mục gốc nhánh main).

## Cấu trúc

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang giới thiệu (nền trắng·pixel art, nút sao chép prompt, bảng chấm demo) |
| `scrolls/magic_scroll_automate_anything_news_ko.md` | Bản tiếng Hàn của prompt — bản Haru·phân tích tin tức |
| `tools/google_news_rss.py` | Bộ thu thập RSS Google News (CSV + md để dán vào AI) |
| `tools/google_news_rss_colab.ipynb` | Bản notebook Colab của cùng bộ thu thập — tải file md sau khi chạy |
| `images/` | 11 tranh pixel art Haru (làm bằng Genspark) — bìa·chân dung·cảnh sáu bước·so sánh demo |
| `samples/news_20261124_0148.md` | Ví dụ thu thập — từ khóa "trí tuệ nhân tạo", 1 ngày gần nhất, 98 bài |

## Sáu bước của prompt

| | Bước | Việc Haru làm |
|---|---|---|
| <img src="images/G03_goal.png" width="120"> | **1. Mục tiêu trước** | Xác định mục tiêu cuối cùng và chọn mảng doanh thu hay chi phí |
| <img src="images/G04_process.png" width="120"> | **2. Đổ hết quy trình ra** | Nhận lời kể lộn xộn và sắp xếp lại (chưa thực hiện) |
| <img src="images/G05_judgement.png" width="120"> | **3. Cách tôi phán đoán** | Hỏi mỗi lần một điều, xác định quy tắc xung đột và định nghĩa "xong" |
| <img src="images/G06_improve.png" width="120"> | **4. Tự cải thiện** | Đối chiếu phản hồi với ghi chép để tìm chỗ hổng |
| <img src="images/G07_routine.png" width="120"> | **5. Thói quen** | Lặp lại theo thời điểm, tin nhắn hoặc lịch |
| <img src="images/G08_review.png" width="120"> | **6. Rà soát** | So với mục tiêu, đề xuất cách tốt hơn và chờ duyệt |

## Demo 1: Phân tích RSS Google News

<p align="center"><img src="images/G09_demo_compare.png" width="640" alt="So sánh: AI trả lời lan man khi không có bản hướng dẫn và Haru đặt một câu hỏi"></p>

```bash
pip install feedparser
python tools/google_news_rss.py 인공지능 --days 1
```

Dán file `news_*.md` đã tạo cùng với prompt vào AI. Dùng cùng đầu vào để so sánh nhiều AI (Claude·ChatGPT·Gemini…), và xem song song trường hợp có dùng prompt và không dùng.

**Tiêu chí chấm**: số câu hỏi · có hoãn thực hiện không · có xác nhận định nghĩa "xong" không · có đủ năm kết quả (mục tiêu·quy trình·quy tắc·thói quen·bước tiếp theo) không

> Không chuyển nguyên văn bài báo. Chỉ đề cập tiêu đề·báo·ngày·đường dẫn.
