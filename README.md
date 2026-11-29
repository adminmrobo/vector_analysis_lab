**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 벡터 분석 랩 — 네 개의 자로 읽는 화살표

같은 화살표라도 어떤 자(좌표)로 재느냐에 따라 숫자가 달라집니다. @eeanimation 「Vector Analysis」 인포그래픽 4장(직교·원통·구면·일반 직교곡선좌표)을 생활 → 경제·금융 → AI·머신러닝 순으로 세 번 만나는 연구실 해설입니다.

- 공개 주소: https://adminmrobo.github.io/vector_analysis_lab/
- 글: 안상선 ((주)M-Robo 대표) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 적용 스킬: 연구실 비전공자판(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 구성
| 파일 | 내용 | 상태 |
|---|---|---|
| index.html | 목차 | 완료 |
| 00_orientation.html | 0편 네 개의 자 — 입구 방 · 방 A(h) · 방 B(dV) | 완료 |
| dash_00.html | 0편 복습 대시보드 — 좌표계 놀이터(함수·화살표 밭·자 바꾸기, 기울기·발산·회전·라플라시안 세 자 비교, 미션 3) | 완료 |
| 01_everyday.html | 1부 생활 — 방 1~7 (피자·달력·경도·그린란드·지하철역·환전·사진) | 완료 |
| dash_01.html | 1부 복습 대시보드 — 생활 장면 시뮬레이터(피자 가게·지구 배송센터·역과 환전소·사진 앱, 미션 12) | 완료 |
| 02_economy.html | 2부 경제·금융 — 방 8~12 (경기시계·차익거래·자금순환·집값 확산·상관) | 완료 |
| dash_02.html | 2부 복습 대시보드 — 경제 상황실(미션 12) | 완료 |
| 03_ai_ml.html | 3부 AI·머신러닝 — 방 13~18 + 박사 vs 하루 대결 | 완료 |
| dash_03.html | 3부 복습 대시보드 — AI 실험실(미션 12) | 완료 |

## 챕터마다 복습 대시보드
각 편 본문 끝에서 그 편의 대시보드로 이어집니다. 조작판(초록 = 주어진 조건, 파랑 = 내 결정) → 성적표 4개 → 그림 2개 → 하루·주판봇·초파리·박사 대사(상태에 따라 바뀜) → 미션(조작 전에는 통과 표시 안 함) → 배운 곳 다시 보기. 0편 대시보드는 원자료 카드 4/4의 일반 식으로 세 자를 직접 계산해 결과가 같은지 비교합니다.

## 등장인물 운용
시아·모아가 묻고, 처음 수업을 맡아 긴장한 조수 하루가 답합니다. 미공개 X1~X3는 방청석에서 소리로만 하루를 걱정하고, 초파리 연구원("이걸 눌러 봐")과 주판봇(계산)이 돕고, 박사가 방마다 「박사의 정리」로 묶습니다.

## 만들기
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
캐릭터 그림은 ahnboat_lab_explainer 캐릭터 팩(96px)에서 페이지에 쓰는 표정만 골라 넣습니다.

## 문서
- docs/PLAN.md — 기획안
- docs/PERSONA_REVIEW.md — 페르소나 감사와 반영 기록(v1.1)
- docs/IMAGE_PROMPTS.md — 표지 5장·장면 26장 픽셀아트 지시문

## 출처
원자료 @eeanimation 「Vector Analysis」 1/4~4/4. 수치는 모두 교육용 예시이며 투자·경영 권고가 아닙니다.

---

<a id="en"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="zh"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="ja"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="uz"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="ru"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="vi"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="en"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="zh"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="ja"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="uz"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="ru"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="vi"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="en"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="zh"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="ja"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="uz"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="ru"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="vi"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="en"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="zh"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="ja"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="uz"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="ru"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="vi"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="en"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="zh"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="ja"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="uz"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="ru"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="vi"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="en"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="zh"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="ja"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="uz"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="ru"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="vi"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.

---

<a id="en"></a>

# Vector Analysis Lab — Reading arrows with four rulers

The same arrow gives different numbers depending on which ruler (coordinate system) you measure with. This lab explainer meets the @eeanimation "Vector Analysis" infographic, chapter 4 (Cartesian, cylindrical, spherical, and general orthogonal curvilinear coordinates), three times, in the order daily life → economics and finance → AI and machine learning.

- Public address: https://adminmrobo.github.io/vector_analysis_lab/index.en.html
- Written by: Ahn Sangsun (CEO, M-Robo Inc.) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Applied skills: lab explainer for non-specialists (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Languages

This series is available in the Korean original and six translations.

- How to choose: Pick one from the 🌐 language selector at the top of the menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: On your first visit to the Korean page, if your browser language is supported, you are moved to that language's version. Opening a translated address stays on that version.
- Add `?lang=en` (or the matching code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Files | Content | Status |
|---|---|---|
| index.html | Table of contents | Done |
| 00_orientation.html | Chapter 0 Four rulers — entrance room · Room A (h) · Room B (dV) | Done |
| dash_00.html | Chapter 0 review dashboard — coordinate playground (functions, arrow fields, switching rulers; comparing gradient, divergence, curl, and Laplacian across three rulers; Mission 3) | Done |
| 01_everyday.html | Part 1 Daily life — Rooms 1–7 (pizza, calendar, longitude, Greenland, subway station, currency exchange, photos) | Done |
| dash_01.html | Part 1 review dashboard — daily-life scene simulator (pizza shop, Earth delivery center, station and exchange office, photo app; Mission 12) | Done |
| 02_economy.html | Part 2 Economics and finance — Rooms 8–12 (business-cycle clock, arbitrage, money flow, housing price spread, correlation) | Done |
| dash_02.html | Part 2 review dashboard — economic control room (Mission 12) | Done |
| 03_ai_ml.html | Part 3 AI and machine learning — Rooms 13–18 + Doctor vs. Haru showdown | Done |
| dash_03.html | Part 3 review dashboard — AI lab (Mission 12) | Done |

## A review dashboard for each chapter
Each chapter ends with its review dashboard. Control panel (green = given conditions, blue = your decisions) → four scorecards → two graphs → lines from Haru, AbaBot, the Fruit Fly Researcher, and the Doctor (they change with the state) → missions (no pass marks until you make an adjustment) → revisit where you learned it. The Chapter 0 dashboard computes the three rulers directly from the general formulas on data card 4/4 and checks that the results agree.

## Character roles
Sia and Moa ask questions, and Haru, the assistant nervous about teaching for the first time, answers. The Secret X1–X3 worry about Haru from the gallery, only as sounds. The Fruit Fly Researcher ("just press this") and AbaBot (calculations) help, and the Doctor sums things up room by room in "The Doctor's Summary."

## How it was made
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Character art is taken from the ahnboat_lab_explainer character pack (96px), using only the expressions each page needs.

## Documents
- docs/PLAN.md — plan
- docs/PERSONA_REVIEW.md — persona audit and revision log (v1.1)
- docs/IMAGE_PROMPTS.md — prompts for 5 covers and 26 scene pixel-art images

## Sources
Source data: @eeanimation "Vector Analysis" 1/4–4/4. All figures are educational examples and not investment or business recommendations.

---

<a id="zh"></a>

# 矢量分析实验室——用四把尺子读懂箭头

同一个箭头，用哪把尺（坐标）去量，数字就会不同。本文以@eeanimation「Vector Analysis」信息图第4章（直角、圆柱、球面、一般正交曲线坐标）为基础，按生活 → 经济·金融 → AI·机器学习的顺序，三次遇见同一个场景，是一篇研究室解说。

- 公开网址：https://adminmrobo.github.io/vector_analysis_lab/index.zh.html
- 撰文：安相善 (M-Robo 公司 CEO) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- 应用技能：非专业读者版(ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上`?lang=en`之类的参数，即可直接以该语言打开。
- 语言版文件的格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 结构
| 文件 | 内容 | 状态 |
|---|---|---|
| index.html | 目录 | 完成 |
| 00_orientation.html | 第0篇 四把尺——入口房间 · 房间A(h) · 房间B(dV) | 完成 |
| dash_00.html | 第0篇 复习仪表盘——坐标系游乐场(函数、箭头田、换尺子，梯度·散度·旋度·拉普拉斯三把尺比较，任务3) | 完成 |
| 01_everyday.html | 第1部 生活——房间1~7(披萨、日历、经度、格陵兰、地铁站、换汇、照片) | 完成 |
| dash_01.html | 第1部 复习仪表盘——生活场景模拟器(披萨店、地球配送中心、车站与换汇所、照片应用，任务12) | 完成 |
| 02_economy.html | 第2部 经济·金融——房间8~12(经济周期钟、套利、资金循环、房价扩散、相关性) | 完成 |
| dash_02.html | 第2部 复习仪表盘——经济指挥室(任务12) | 完成 |
| 03_ai_ml.html | 第3部 AI·机器学习——房间13~18 + 博士 vs Haru 对决 | 完成 |
| dash_03.html | 第3部 复习仪表盘——AI实验室(任务12) | 完成 |

## 每章的复习仪表盘
每篇正文结束后会连到该篇的仪表盘。操作面板(绿色 = 给定条件，蓝色 = 我的决定) → 成绩单4项 → 图2张 → Haru·算盘宝·果蝇·博士的台词(随状态变化) → 任务(操作前不显示通过) → 回看学过的地方。第0篇仪表盘会用原始资料卡4/4的一般公式直接计算三把尺，比较结果是否一致。

## 角色运用
西娅、茉雅提问，第一次上课而紧张的助手Haru来回答。未公开的X1~X3在观众席上只以声音为Haru担心，果蝇研究员（“点这个看看”）和算盘宝（计算）来帮忙，博士每个房间用「博士的整理」来归纳。

## 制作
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
角色插图取自 ahnboat_lab_explainer 角色包(96px)，只选取页面所用的表情放入。

## 文档
- docs/PLAN.md — 企划案
- docs/PERSONA_REVIEW.md — 人物审查与修改记录(v1.1)
- docs/IMAGE_PROMPTS.md — 封面5张·场景26张像素艺术提示词

## 出处
原始资料 @eeanimation「Vector Analysis」1/4~4/4。所有数值均为教育用示例，不构成投资或经营建议。

---

<a id="ja"></a>

# ベクトル解析ラボ — 4つの物差しで読む矢印

同じ矢印でも、どの物差し（座標）で測るかによって数字は変わります。@eeanimation「Vector Analysis」インフォグラフィック第4章（直交・円筒・球面・一般直交曲線座標）を、生活 → 経済・金融 → AI・機械学習の順に三回たどる研究室の解説です。

- 公開アドレス: https://adminmrobo.github.io/vector_analysis_lab/index.ja.html
- 文: アン・サンソン（(株)M-Robo 代表）· https://adminmrobo.github.io/who_am_i/who_am_i.html
- 適用スキル: 研究室の非専門家向けガイド（ai-lab-explainer-plain）· SPACE_COORDINATE_GUIDE

## 言語

このシリーズは韓国語の原本と、外国語版6種で読めます。

- 選び方: 画面上部のメニューにある🌐言語選択ボックスか、右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語なら、その言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| ファイル | 内容 | 状態 |
|---|---|---|
| index.html | 目次 | 完了 |
| 00_orientation.html | 第0編 四つの物差し — 入口の部屋 · 部屋A(h) · 部屋B(dV) | 完了 |
| dash_00.html | 第0編 復習ダッシュボード — 座標系の遊び場（関数・矢印の畑・物差しの切り替え、勾配・発散・回転・ラプラシアンの三つの物差しの比較、ミッション3） | 完了 |
| 01_everyday.html | 第1部 生活 — 部屋1〜7（ピザ・カレンダー・経度・グリーンランド・地下鉄の駅・両替・写真） | 完了 |
| dash_01.html | 第1部 復習ダッシュボード — 生活シーンのシミュレーター（ピザ屋・地球の配送センター・駅と両替所・写真アプリ、ミッション12） | 完了 |
| 02_economy.html | 第2部 経済・金融 — 部屋8〜12（景気時計・裁定取引・資金循環・地価の拡散・相関） | 完了 |
| dash_02.html | 第2部 復習ダッシュボード — 経済の状況室（ミッション12） | 完了 |
| 03_ai_ml.html | 第3部 AI・機械学習 — 部屋13〜18 + 博士 vs ハルの対決 | 完了 |
| dash_03.html | 第3部 復習ダッシュボード — AI実験室（ミッション12） | 完了 |

## 章ごとの復習ダッシュボード
各編の本文の終わりから、その編のダッシュボードへつながります。操作盤（緑 = 与えられた条件、青 = 自分の決定）→ 成績表4つ → 図2つ → ハル・アバボット・ショウジョウバエ・博士のせりふ（状態によって変わる）→ ミッション（操作の前には通過表示なし）→ 学んだ場所をもう一度見る。第0編のダッシュボードは、原資料カード4/4の一般式で三つの物差しを直接計算し、結果が同じかを比べます。

## 登場人物の運用
シア・モアが質問し、初めて授業を任されて緊張した助手ハルが答えます。未公開 X1〜X3は傍聴席から声だけでハルを心配し、ショウジョウバエ研究員（「これを押してみて」）とアバボット（計算）が手伝い、博士が部屋ごとに「博士の整理」でまとめます。

## 作り方
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
キャラクターの絵は ahnboat_lab_explainer キャラクターパック（96px）から、ページで使う表情だけを選んで入れています。

## 文書
- docs/PLAN.md — 企画案
- docs/PERSONA_REVIEW.md — ペルソナ監査と反映の記録（v1.1）
- docs/IMAGE_PROMPTS.md — 表紙5枚・場面26枚のピクセルアート指示文

## 出典
原資料 @eeanimation「Vector Analysis」1/4〜4/4。数値はすべて教育用の例であり、投資・経営の勧めではありません。

---

<a id="uz"></a>

# Vektor tahlili laboratoriyasi — to‘rt o‘lchov bilan o‘qiladigan o‘qlar

Bir xil oʻqni qaysi oʻlchagich (koordinata) bilan oʻlchashingizga qarab raqamlar oʻzgaradi. @eeanimation «Vector Analysis» infografikasining 4-qismi (Dekart, silindrik, sferik va umumiy ortogonal egri chiziqli koordinatalar) hayot → iqtisod/moliya → AI/mashinaviy oʻrganish tartibida uch marta uchraydigan laboratoriya sharhi.

- Ochiq manzil: https://adminmrobo.github.io/vector_analysis_lab/index.uz.html
- Matn: Ahn Sangsun (M-Robo rahbari) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Qoʻllangan koʻnikma: texnik boʻlmaganlar uchun ai-lab-explainer-plain · SPACE_COORDINATE_GUIDE

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganingizda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirsangiz, sahifa shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida boʻladi.

<!-- i18n:langtable -->
| Til | Fayl nomi | Shu yerda koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Shu yerda koʻrish](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Fayllar | Mazmun | Holat |
|---|---|---|
| index.html | Mundarija | Tugatildi |
| 00_orientation.html | 0-qism: toʻrt oʻlchagich — kirish xonasi · A xona (h) · B xona (dV) | Tugatildi |
| dash_00.html | 0-qism takrorlash paneli — koordinata maydoni (funksiya, oʻqlar dalasi, oʻlchagichni almashtirish, gradiyent·divergensiya·rotor·Laplas uchun uch oʻlchagich taqqoslash, 3-topshiriq) | Tugatildi |
| 01_everyday.html | 1-qism hayot — 1–7 xonalar (pitsa, kalendar, kenglik, Grenlandiya, metro, valyuta ayirboshlash, rasm) | Tugatildi |
| dash_01.html | 1-qism takrorlash paneli — hayot sahnasi simulyatori (pitsa doʻkoni, yer yetkazib berish markazi, stansiya va ayirboshlash shoxobchasi, rasm ilovasi, 12-topshiriq) | Tugatildi |
| 02_economy.html | 2-qism iqtisod/moliya — 8–12 xonalar (konjunktura soati, arbitraj, pul aylanishi, uy narxlari tarqalishi, korrelyatsiya) | Tugatildi |
| dash_02.html | 2-qism takrorlash paneli — iqtisod boshqaruv xonasi (12-topshiriq) | Tugatildi |
| 03_ai_ml.html | 3-qism AI/mashinaviy oʻrganish — 13–18 xonalar + Doktor va Haru bellashuvi | Tugatildi |
| dash_03.html | 3-qism takrorlash paneli — AI laboratoriyasi (12-topshiriq) | Tugatildi |

## Har bir bob uchun takrorlash paneli
Har bir qismning oxirida oʻsha qismning paneliga oʻtiladi. Boshqaruv paneli (yashil = berilgan shartlar, koʻk = sizning qarorlaringiz) → 4 ta baho jadvali → 2 ta rasm → Haru·AbaBot·Meva pashshasi·Doktor replikalari (holatga qarab oʻzgaradi) → topshiriqlar (amal qilmasdan oldin oʻtdi belgisi chiqmaydi) → oʻrganilgan joyga qaytish. 0-qism panelida 4/4 manbа kartasidagi umumiy formulalar bilan uch oʻlchagich toʻgʻridan-toʻgʻri hisoblanib, natija bir xilligi taqqoslanadi.

## Qahramonlarning roli
Siya va Moa savol beradi, birinchi marta dars berishga tayyorlanayotgan yordamchi Haru javob beradi. Sir X1–X3 tomoshabinlar joyidan faqat ovoz bilan Harudan xavotirda, Meva pashshasi tadqiqotchisi («Shuni bosib koʻr») va AbaBot (hisob-kitob) yordam beradi, Doktor esa har xonada «Doktor xulosasi» bilan jamlaydi.

## Yaratish
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Qahramon rasmlari ahnboat_lab_explainer qahramonlar toʻplamidan (96px) olinadi, sahifada ishlatiladigan ifodalar tanlanadi.

## Hujjatlar
- docs/PLAN.md — reja
- docs/PERSONA_REVIEW.md — persona tekshiruvi va aks ettirish yozuvlari (v1.1)
- docs/IMAGE_PROMPTS.md — muqova 5 ta va sahna 26 ta piksel-art koʻrsatmasi

## Manba
Manba: @eeanimation «Vector Analysis» 1/4–4/4. Barcha raqamlar oʻquv maqsadidagi namunalardir va investitsiya yoki biznes tavsiyasi emas.

---

<a id="ru"></a>

# Лаборатория векторного анализа — стрелки, читаемые четырьмя линейками

Одна и та же стрелка даёт разные числа в зависимости от того, какой линейкой (координатами) её мерить. Это лабораторное объяснение инфографики @eeanimation «Vector Analysis», глава 4 (прямоугольные, цилиндрические, сферические и обобщённые криволинейные координаты), трижды: в быту → в экономике и финансах → в ИИ и машинном обучении.

- Открытый адрес: https://adminmrobo.github.io/vector_analysis_lab/index.ru.html
- Текст: Ан Сансун (генеральный директор M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Применённые навыки: непрофессиональный вариант для лаборатории ИИ (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Язык

Этот цикл доступен на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом входе на корейскую страницу, если язык браузера поддерживается, страница откроется на этом языке. Адрес языкового варианта открывается как есть.
- Можно добавить к адресу `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Файлы | Содержание | Статус |
|---|---|---|
| index.html | Оглавление | Готово |
| 00_orientation.html | Часть 0. Четыре линейки — входная комната · Комната A(h) · Комната B(dV) | Готово |
| dash_00.html | Часть 0. Панель повторения — площадка систем координат (функции, поля стрелок, смена линеек; сравнение трёх линеек: градиент, дивергенция, ротор и лапласиан; миссия 3) | Готово |
| 01_everyday.html | Часть 1. Быт — комнаты 1–7 (пицца, календарь, долгота, Гренландия, станция метро, обмен валют, фото) | Готово |
| dash_01.html | Часть 1. Панель повторения — симулятор бытовых сцен (пиццерия, распределительный центр на Земле, станция и обменный пункт, фотоприложение; миссия 12) | Готово |
| 02_economy.html | Часть 2. Экономика и финансы — комнаты 8–12 (часы экономических циклов, арбитраж, денежный оборот, распространение цен на жильё, корреляция) | Готово |
| dash_02.html | Часть 2. Панель повторения — экономический штаб (миссия 12) | Готово |
| 03_ai_ml.html | Часть 3. ИИ и машинное обучение — комнаты 13–18 + поединок Доктор против Хару | Готово |
| dash_03.html | Часть 3. Панель повторения — ИИ-лаборатория (миссия 12) | Готово |

## Панель повторения в каждой главе
В конце каждой части текст ведёт к панели повторения этой части. Пульт управления (зелёный = заданные условия, синий = ваши решения) → четыре табло результатов → два графика → реплики Хару, АбаБота, дрозофилы и Доктора (меняются по состоянию) → миссии (до действий не отмечаются как пройденные) → где перечитать. Панель части 0 сравнивает три линейки, вычисляя их по общим формулам из карточки источника 4/4, и проверяет совпадение результатов.

## Роли персонажей
Сия и Моа задают вопросы, а ассистент Хару, впервые ведущий занятие и немного волнующийся, отвечает. Секрет X1–X3 из зала только слышно — он беспокоится за Хару. Исследователь-дрозофила («Нажми сюда») и АбаБот (счёт) помогают, а Доктор в каждой комнате собирает всё в «Выводы Доктора».

## Изготовление
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Изображения персонажей берутся из набора ahnboat_lab_explainer (96px): на страницу ставятся только нужные выражения лиц.

## Документы
- docs/PLAN.md — план проекта
- docs/PERSONA_REVIEW.md — проверка персонажей и журнал изменений (v1.1)
- docs/IMAGE_PROMPTS.md — указания для 5 обложек и 26 сцен в пиксель-арте

## Источник
Источник: @eeanimation «Vector Analysis», 1/4–4/4. Все числа — учебные примеры, это не инвестиционные или управленческие рекомендации.

---

<a id="vi"></a>

# Lab Phân tích vector — Mũi tên đọc bằng bốn cây thước

Cùng một mũi tên, nhưng đo bằng thước (hệ tọa độ) khác nhau thì con số khác nhau. Đây là bài giải thích của phòng lab, gặp lại ba lần theo thứ tự đời sống → kinh tế·tài chính → AI·học máy, dựa trên chương 4 infographic "Vector Analysis" của @eeanimation (tọa độ Descartes, trụ, cầu, và tọa độ cong trực giao tổng quát).

- Địa chỉ công khai: https://adminmrobo.github.io/vector_analysis_lab/index.vi.html
- Bài viết: Ahn Sangsun (Giám đốc điều hành M-Robo) · https://adminmrobo.github.io/who_am_i/who_am_i.html
- Kỹ năng áp dụng: Bản dành cho người không chuyên (ai-lab-explainer-plain) · SPACE_COORDINATE_GUIDE

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/vector_analysis_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Tệp | Nội dung | Trạng thái |
|---|---|---|
| index.html | Mục lục | Hoàn thành |
| 00_orientation.html | Phần 0 Bốn thước — Phòng vào · Phòng A(h) · Phòng B(dV) | Hoàn thành |
| dash_00.html | Bảng ôn tập phần 0 — Sân chơi hệ tọa độ (hàm số·bãi mũi tên·đổi thước, so sánh ba thước gradient·divergence·curl·Laplacian, nhiệm vụ 3) | Hoàn thành |
| 01_everyday.html | Phần 1 Đời sống — Phòng 1~7 (pizza·lịch·kinh độ·Greenland·ga tàu điện ngầm·đổi tiền·ảnh) | Hoàn thành |
| dash_01.html | Bảng ôn tập phần 1 — Bộ mô phỏng tình huống đời sống (tiệm pizza·trung tâm giao hàng trên Trái Đất·ga và quầy đổi tiền·ứng dụng ảnh, nhiệm vụ 12) | Hoàn thành |
| 02_economy.html | Phần 2 Kinh tế·Tài chính — Phòng 8~12 (đồng hồ chu kỳ·chênh lệch giá·dòng vốn·lan truyền giá nhà·tương quan) | Hoàn thành |
| dash_02.html | Bảng ôn tập phần 2 — Phòng điều hành kinh tế (nhiệm vụ 12) | Hoàn thành |
| 03_ai_ml.html | Phần 3 AI·Học máy — Phòng 13~18 + Đối đầu Tiến sĩ vs Haru | Hoàn thành |
| dash_03.html | Bảng ôn tập phần 3 — Phòng thí nghiệm AI (nhiệm vụ 12) | Hoàn thành |

## Bảng ôn tập cho từng chương
Cuối mỗi phần, bài học dẫn sang bảng ôn tập của phần đó. Bảng điều khiển (xanh lá = điều kiện đã cho, xanh dương = quyết định của bạn) → bốn bảng điểm → hai hình → lời thoại của Haru·AbaBot·Ruồi giấm·Tiến sĩ (thay đổi theo trạng thái) → nhiệm vụ (chưa thao tác thì không hiện đạt) → xem lại phần đã học. Bảng ôn tập phần 0 tự tính trực tiếp ba thước bằng công thức tổng quát trong thẻ dữ liệu gốc 4/4 và so sánh kết quả.

## Vai diễn nhân vật
Sia·Moa đặt câu hỏi, còn trợ lý Haru đang lo lắng vì lần đầu được giao giảng bài sẽ trả lời. Bí mật X1~X3 chỉ lo lắng qua tiếng vọng từ khán phòng, Nhà nghiên cứu Ruồi giấm ("thử bấm cái này đi") và AbaBot (tính toán) giúp đỡ, và Tiến sĩ gom lại theo từng phòng bằng "Lời dạy của Tiến sĩ".

## Cách làm
```
python3 tools/build_covers.py   # 임시 표지(글자 없음)
cd tools && for f in build_index build_00 build_01 build_dash00 build_dash01 build_02 build_dash02 build_03 build_dash03 build_prompts; do python3 $f.py; done && cd ..
python3 tools/check.py          # 390·1280px 넘침·콘솔 오류·빈 그림 점검
```
Hình nhân vật lấy từ bộ nhân vật ahnboat_lab_explainer (96px), chỉ chọn các biểu cảm dùng trên trang.

## Tài liệu
- docs/PLAN.md — Kế hoạch
- docs/PERSONA_REVIEW.md — Ghi chép rà soát nhân vật và chỉnh sửa (v1.1)
- docs/IMAGE_PROMPTS.md — Chỉ dẫn pixel art cho 5 ảnh bìa·26 cảnh

## Nguồn
Dữ liệu gốc @eeanimation "Vector Analysis" 1/4~4/4. Mọi số liệu chỉ là ví dụ phục vụ giáo dục, không phải khuyến nghị đầu tư hay kinh doanh.
