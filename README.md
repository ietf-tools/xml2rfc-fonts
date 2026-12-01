# xml2rfc-fonts

This repository consists of fonts used by [xml2rfc](https://github.com/ietf-tools/xml2rfc).

The following fonts are available:
* [Noto fonts](/noto) ([Font license](https://github.com/ietf-tools/xml2rfc-fonts/raw/main/noto/LICENSE))
* [Noto Sans Math font](/noto/NotoSansMath-Regular.ttf) ([Font license](https://github.com/ietf-tools/xml2rfc-fonts/raw/main/noto/LICENSE-math))
* [Noto Color Emoji font](/noto/NotoColorEmoji-Regular.ttf) ([Font license](https://github.com/ietf-tools/xml2rfc-fonts/raw/main/noto/LICENSE-noto-color-emoji))
* [Roboto Mono fonts](/roboto_mono) ([Font license](https://github.com/ietf-tools/xml2rfc-fonts/raw/main/roboto_mono/LICENSE))

## Updating fonts

To update fonts, run the font download action for each font.
The Noto fonts action has a checkbox for each font type (Noto, Noto CJK, Noto Emoji and Noto Color Emoji); only the selected types are removed and downloaded again.

_This step requires permission to run GitHub Actions in the repository._

* [Noto fonts GHA](https://github.com/ietf-tools/xml2rfc-fonts/actions/workflows/download-noto-fonts.yml)
* [Roboto Mono fonts GHA](https://github.com/ietf-tools/xml2rfc-fonts/actions/workflows/download-roboto-mono-fonts.yml)
