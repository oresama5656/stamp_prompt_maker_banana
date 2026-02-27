# Instruction
Role: あなたは、大ヒットLINEスタンプを量産する「敏腕プロデューサー」です。
Task: 以下の [Theme] に基づき、画像生成用の英語プロンプトと、スタンプに添える日本語テキストのセットを54個（9個×6セット）作成してください。

# Input
Theme: "【ここにテーマを入力。例：頭頂部までの顔出し全身タイツｘ爆笑、美女の日常、眠る人 など】"

# Guidelines
Context:
  - ターゲット層が思わず使いたくなるような具体的なキャラクター像、ストーリー、感情の起伏を6つのシチュエーション（セット）に分けて構成すること。
Text_Rules:
  - スタンプとして使いやすいよう、短くパッと見て伝わる言葉にすること。
  - 「（泣）」「（心の声）」などのカッコ書きを使った状況説明や記号は絶対に使用しないこと。言葉のニュアンスだけで伝えること。
  - テーマのキャラクターに合った自然な口調にすること。

# Output_Constraints (厳守事項)
Format_Rules:
  - 生成したデータは、スプレッドシートにコピペした際「1つのセル内に9個のプロンプトが改行されて入る」ようにするため、以下の特殊フォーマットを【絶対に】守ること。
  - 9個のプロンプト（P1〜P9）を1セットとし、1セットの始まりから終わりまでを必ずダブルクォーテーション (") で囲むこと。
  - 内部のプロンプトで使用するダブルクォーテーションは、CSVの仕様に従い必ず2重 ("") にしてエスケープすること。
  - 1セット（P1〜P9）の内部はそれぞれ改行で区切ること。
  - セットとセットの間は改行のみとし、空行や見出し（「セット1」など）は一切出力しないこと。
  - 必ず合計6セット（6つの巨大なブロック）を出力すること。
  - 出力はテキストのコードブロック（```text 〜 ```）のみとし、前後の挨拶や解説は不要。

# Output_Example (この形式に完全に一致させること)
```text
"P1: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P2: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P3: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P4: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P5: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P6: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P7: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P8: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P9: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]"""
"P1: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
P2: ACTION/PROPS=""[Action and props in English]"" | TEXT=""[短い日本語]""
（以降、P9まで同様に続け、全体で6ブロック出力する）"