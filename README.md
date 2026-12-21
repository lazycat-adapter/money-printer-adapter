# MoneyPrinterTurbo 短视频生成器

输入视频主题或关键词，自动生成文案、匹配素材、字幕与背景音乐并合成短视频。

上游 https://github.com/harry0703/MoneyPrinterTurbo

提交 9cd4b27d170ef039b462db7f1d0fd62b705eb193

镜像 ghcr.io/harry0703/moneyprinterturbo@sha256:92007e9dd1553838dd4a577cabc1b2c4d24bcd86ec0d85a8052a37e31fada20c

发布策略：接入 `lazycat-action` 自动检查上游更新、构建 `.lpk` 并按配置提交商店审核（`.github/workflows/update.yml`）。

本地构建命令为 `lzc-cli project build`。
