<p align="center">
  <img src="assets/hero.png" width="100%" alt="Creative Intelligence — Turn Ideas into Stunning Visuals">
</p>

# Creative Intelligence

[English](#creative-intelligence) · [日本語](#日本語版)

**Give someone a reason to pause and something worth taking away.**

A reusable Agent Skill for designing images people can understand in a moving feed. It helps an agent decide what a reader should notice, choose how to show it, and check whether the finished image delivers. Sometimes the strongest recommendation is to publish the text on its own.

## Visual example: before and after

The repository owner supplied this example of applying Creative Intelligence to a Japanese-language earnings post. The original design leads with two financial figures. The revised design leads with the takeaway — **profit grew faster than revenue** — and uses a character as a visual guide.

| Before — figures first | After — meaning first |
| :---: | :---: |
| [![Original earnings graphic with figures and notes](assets/before.jpeg)](assets/before.jpeg) | [![Revised earnings graphic with a takeaway headline and character guide](assets/after.jpeg)](assets/after.jpeg) |

*Click either image to view it at full size. The Japanese-language images are the original supplied examples.*

| Before | After |
| --- | --- |
| The reader encounters the figures first and finds the interpretation below. | The reader encounters the meaning first, then the supporting figures. |
| Both growth rates share the same visual emphasis. | Distinct colors and grouped figures distinguish the two measures. |
| The caveat appears in the notes. | The caveat has a visible place in the main composition. |

The reported figures remain the same. The point is to change the reading path, not the underlying claim. This is an example of creative direction, not a measured engagement improvement or an independent verification of the reported financial figures. Other subjects may call for a chart, a photograph, a comic, or no image at all.

## How it approaches design

A reader might pause over a number and still have no idea why it matters. This skill asks what the reader can take away from the comparison, whether it deserves their attention, and what they might want to do with it later. That answer guides the choice between a chart, a photograph, a comic, or a different form.

Define your brand personality once as a short list of traits. Keep those traits, factual accuracy, and reader value consistent. Give the agent latitude to change the visual treatment as the audience, the subject, and the evidence change.

## The creative intelligence loop

<p align="center">
  <img src="assets/creative-loop-en.png" width="680" alt="AI-X autonomous design thinking: observe, ideate, prototype, validate, evolve, and repeat.">
</p>

The five stages are a conceptual summary of the skill's nine-step workflow, not a separate automated system. Observation informs new hypotheses; prototypes are inspected; available audience evidence informs the next design. The loop keeps changing the visual approach without changing the commitments to accuracy, trust, brand personality, and reader value.

## Install and use

1. In your agent's supported skills directory, create a folder named `creative-intelligence`.
2. Copy [SKILL.md](SKILL.md) into that folder and reload skills if your agent requires it. The skill is self-contained.
3. Invoke `creative-intelligence` by name. For an agent without skill discovery, attach the file and ask it to follow the instructions.

Supply the source material, your brand traits, the intended reader, the destination, and the deliverable you want. For example:

> Use creative-intelligence with the attached library floor plan. Our voice is patient, practical, and welcoming. Help a first-time visitor see how to reach the returns desk from the entrance. Propose two visual approaches for a mobile feed, choose one, and give me a production brief. Preserve the route shown on the plan.

You can also request a finished image when your agent has suitable production tools, attach an existing export for a phone-size critique, or bring post metrics for a retrospective. The agent should tell you which checks it could perform.

## How the learning loop works

Before production, record the reader's intended action and a prediction you can check. After publication, compare the post with similar posts from your own account at the same age. If saves matter and the platform exposes them, compare save rates and retain the underlying counts. Record missing measurements as unknown.

Keep a dated ledger of references, prompts, methods, results, sample sizes, confidence, and the next experiment. If the agent has no authorized place to save it, it returns an entry you can carry into the next session.

Review the work weekly and the creative strategy monthly. Start with roughly half the work refining proven approaches, three tenths extending them, and one fifth exploring unfamiliar ones. Adjust that mix as evidence accumulates. Use a single-variable comparison when you want to investigate a specific effect.

## What this is not

The skill supplies creative direction and a way to test it. It includes no fixed visual template, image generator, analytics integration, or publishing automation. Its phone-feed checks are editorial judgments. Claims about actual reader behavior need observations from the audience.

---

## 日本語版

**目を止める理由をつくり、持ち帰る価値を届ける。**

流れていくSNSのタイムラインでも、読者が内容を理解できる画像を設計するための、再利用可能なエージェントスキルです。何に注目してもらうか、どう見せるか、完成画像が目的を果たしているかをAIが判断します。文章だけで伝える方が効果的な場合は、画像を作らない選択もします。

### 実例：Before / After

作者が提供した決算解説画像を題材に、Creative Intelligenceを使った変化を紹介します。Beforeは数字を先に提示する構成。Afterは**「売上より、利益が伸びた。」**という変化点を先に伝え、キャラクターを案内役として活用する構成です。

| Before — 数字を先に伝える | After — 意味を先に伝える |
| :---: | :---: |
| [![数値と注目ポイントを掲載した元の決算画像](assets/before.jpeg)](assets/before.jpeg) | [![決算の変化点を見出しとキャラクターで伝える改善後の画像](assets/after.jpeg)](assets/after.jpeg) |

*画像をクリックすると原寸表示できます。作者提供の画像をそのまま掲載しています。*

| Before | After |
| --- | --- |
| 数字を読み、下部の説明から意味を理解する | 変化点を先に理解し、数字で確かめる |
| 伸び率を同じ色で強調する | 配色と情報のまとまりで2つの数値を区別する |
| 注意点は説明欄に置く | 注意点を目に入りやすい位置に置く |

掲載された数値は同じです。変えるのは事実ではなく、読者が理解する順序です。この実例はデザイン上の変化を示すもので、投稿結果の向上や決算数値の独立検証を示すものではありません。題材によっては、グラフ、写真、漫画、あるいは画像を使わない選択が適しています。

### デザインへのアプローチ

読者は数字に目を止めても、それがなぜ重要なのか分からないことがあります。このスキルは、比較から何を理解できるか、注目する価値があるか、後でどう活用できるかを考えます。その答えをもとに、グラフ、写真、漫画などから適した表現を選びます。

ブランドの個性を短い特性のリストとして一度定義します。ブランドの個性、事実の正確性、読者に届ける価値は維持しながら、読者・題材・根拠に応じて表現方法を変える自由をAIに与えます。

### 自律型デザイン思考のループ

<p align="center">
  <img src="assets/creative-loop-ja.jpeg" width="680" alt="AI-X 自律型デザイン思考：観測、発想、試作、検証、進化を繰り返す。">
</p>

観測・発想・試作・検証・進化の5段階は、SKILLに記載された9ステップの制作手順を概念的に整理したものです。観測から新しい表現仮説を立て、試作を検証し、取得できた投稿結果を次の制作に生かします。固定テンプレートではなく、継続的な進化を目指します。

### インストールと使い方

1. 利用するエージェントが対応するスキルディレクトリに `creative-intelligence` フォルダを作成します。
2. [SKILL.md](SKILL.md) をそのフォルダにコピーし、必要に応じてスキルを再読み込みします。スキルは単体で完結しています。
3. `creative-intelligence` を名前で呼び出します。スキルの自動検出に対応しないエージェントでは、ファイルを添付し、その指示に従うよう依頼します。

元資料、ブランドの特性、想定読者、掲載先、希望する成果物を伝えます。例えば：

> creative-intelligenceを使って、添付した図書館のフロアマップをもとに、初めて訪れる人が入口から返却カウンターまでの道順を理解できる画像を考えてください。ブランドの個性は、丁寧で実用的、親しみやすいことです。スマートフォンのタイムライン向けに2種類の表現案を出し、1つを選んで制作指示書を作成してください。地図上の経路は変えないでください。

対応ツールがあれば完成画像の制作も依頼できます。既存画像を添付してスマートフォン表示でのレビューを受けたり、投稿指標を渡して振り返ったりすることもできます。実施できた検証と未確認の項目を区別します。

### 学習ループの運用

制作前に、読者に期待する行動と検証可能な仮説を記録します。公開後は、自分のアカウントの類似投稿と、投稿から同じ経過時間で比較します。保存が重要で、プラットフォームから数値を取得できる場合は、保存率とその計算に使った件数を残します。取得できない指標は不明として扱います。

参照資料、プロンプト、制作手法、結果、サンプル数、確信度、次の実験を日付付きの学習台帳に記録します。エージェントに許可された保存先がなければ、次のセッションへ持ち運べる記録を返します。

週次で制作を振り返り、月次でクリエイティブ戦略を見直します。最初は、実績ある表現の改善を約50%、その発展を30%、新しい表現の探索を20%とし、蓄積した根拠に応じて配分を調整します。特定の効果を調べる場合は、主な変数を1つに絞って比較します。

### このスキルが提供しないもの

提供するのは、クリエイティブの判断方法と検証の進め方です。固定の画像テンプレート、画像生成エンジン、分析サービスとの連携、投稿の自動化は含まれません。スマートフォンのタイムラインを想定したチェックは編集上の判断であり、実際の読者行動を主張するには観測データが必要です。
