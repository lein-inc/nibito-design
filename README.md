# ニビト LP デザイン案（パスワード保護）

- 公開: https://lein-inc.github.io/nibito-design/ （pw: nibito-design-2026）
- 生成元: `~/Desktop/claude_data/nibito/lp_design/`（tpl.html → build.py → index.html。平文はこのリポジトリに置かない）
- 画像: `img/` は平文（抽象的な光の写真のみ）
- 暗号化: `STATICRYPT_PASSWORD="nibito-design-2026" npx -y staticrypt ~/Desktop/claude_data/nibito/lp_design/index.html -d . --short --remember 30 -t password_template_mono.html --template-title "ニビト デザイン案 v1" ...`（他の template 引数は nibito-lp/README.md と同じ）
