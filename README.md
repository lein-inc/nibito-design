# ニビト LP デザイン案（パスワード保護）

- 公開: https://lein-inc.github.io/nibito-design/ （pw: nibito-design-2026）
- 生成元: `~/Desktop/claude_data/nibito/lp_design/`（tpl.html → build.py → index.html。平文はこのリポジトリに置かない）
- 画像: `img/` は平文（抽象的な光の写真のみ）
- 暗号化: `STATICRYPT_PASSWORD="nibito-design-2026" npx -y staticrypt ~/Desktop/claude_data/nibito/lp_design/index.html -d . --short --remember 30 -t password_template_mono.html --template-title "ニビト デザイン案 v1" ...`（他の template 引数は nibito-lp/README.md と同じ）

- Ver2（格子を抑えたシンプル版）: https://lein-inc.github.io/nibito-design/v2/ （同じ pw）。生成元 tpl_v2.html → `python3 build.py v2` → v2/index.html → staticrypt -d v2

- カラー案 B（生成りと墨・淡）: https://lein-inc.github.io/nibito-design/c2/ ／ C（白と鉄紺）: https://lein-inc.github.io/nibito-design/c3/ （同じ pw・`python3 build.py c2|c3`）

- プライバシーポリシー（下層）: https://lein-inc.github.io/nibito-design/privacy/ （同じ pw）。生成元 tpl_privacy.html → `python3 build.py privacy`
- 一括公開: `~/Desktop/claude_data/nibito/lp_design/publish.sh "メッセージ"`（v1/c2/c3/v2/privacy をビルド→staticrypt→push）
