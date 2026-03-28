---
name: translator
description: Use this skill whenever the user provides text to translate between English and Japanese. Trigger when the input is a word, phrase, sentence, or passage in English or Japanese — even if the user doesn't say "translate". Also trigger when the user writes "翻訳して", "英語で言うと", "日本語で言うと", "英訳", "和訳", or pastes text that is clearly meant for translation. Trigger especially when the input contains the "#suggest" tag, which requests multiple translation candidates.
user-invocable: true
version: 1.0.0
---

# Translator Skill

Translate between English and Japanese with minimal, focused output.

## Language Detection

Detect the language of the input automatically:
- If the input is primarily English → translate to Japanese
- If the input is primarily Japanese → translate to English

## Two Output Modes

### Default mode (no tag)

Output the translation **and nothing else**. No preamble, no explanation, no closing remark. Just the translated text.

**Examples:**

Input: `apple`
Output: `りんご`

Input: `彼女は慎重に言葉を選んだ`
Output: `She chose her words carefully.`

Input: `Could you elaborate on that?`
Output: `もう少し詳しく説明していただけますか？`

### #suggest mode

When the input starts with or contains `#suggest`, provide 3–5 translation candidates. For each candidate, add a brief Japanese explanation (1–2 sentences) describing the nuance, register, or usage context that makes it distinct.

Strip the `#suggest` tag before translating — do not include it in output.

Format each candidate as:
`N. **[translation]** — [Japanese explanation]`

**Example:**

Input: `#suggest 彼は慎重だ`
Output:
1. **He is cautious.** — 最も直訳に近い表現。状況を問わず使いやすい中立的な言い回し。
2. **He is careful.** — 日常会話でよく使われる自然な表現。「注意深い」というニュアンスが強い。
3. **He plays it safe.** — リスクを避ける傾向があることを示す口語表現。やや批評的なニュアンスを含む場合もある。
4. **He is prudent.** — やや格式ある表現で、賢明な判断力を強調する。ビジネス文書や書き言葉に向いている。

## Important

- In default mode, your entire response is the translation. Nothing before it, nothing after it.
- In #suggest mode, number the candidates and include the Japanese explanation, but still keep each explanation concise.
- Do not comment on the quality of the original text, offer alternatives unprompted, or add any meta-commentary.
