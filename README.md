# HSK 1 in pictures

An illustrated app for learning the HSK 1 Chinese characters. Every character starts as a picture: 人 is a person striding along, 木 is a tree. Pictures snap together into new characters (女 + 子 = 好), and a guided path of 32 short levels leads from the first 32 pictures to all 300 words of the new HSK 1 exam (the syllabus released in November 2025).

- **Path:** each level has about ten learning cards, then a short check quiz. Pass with 80% to open the next level; get every answer right for three stars.
- **Browse:** every picture, picture sum and word stays open to explore, with tone-coloured pinyin, stroke-order animation and tracing.
- **Words:** the 300 words of the new list, plus four from the old one (前面, 后面, 北京, 小姐), which are marked. Levels 1–18 are mostly the words the two lists share; levels 19–32 add the rest.
- **Practise:** mixed quizzes, either across all of HSK 1 or only the levels you've finished.
- **Flash cards:** four piles and a Learned pile (the Leitner system). A card you get right moves up a pile, a card you miss stays, and higher piles come round less often.
- **Read:** 31 short paragraphs and conversations written only with words from the course. Each one is matched to a level. Tap a word for its meaning, show or hide the pinyin and English, listen, then answer two questions.
- **Pinyin on or off:** one switch for the whole app. When it's off, pinyin is covered by a grey bar you can tap to peek.
- **Daily streak:** a day counts once you've done 10 cards or questions anywhere in the app.

## Use it on your phone

Open the app's GitHub Pages address, then:

- **iPhone or iPad:** in Safari, tap Share, then **Add to Home Screen**.
- **Android:** in Chrome, open the menu and tap **Install app** (or **Add to Home screen**).

It then opens full screen from its own icon and works offline: the fonts, stroke data and scripts are all in this repository, and a service worker keeps them on the device. Progress is saved on the device only.

## What's here

| File | What it is |
| --- | --- |
| `index.html` | The whole app: pictures, word list, levels and code |
| `chars.json` | Stroke and outline data for the 302 characters used |
| `pics.json` | The word pictures: one small scene per word and picture sum |
| `hanzi-writer.min.js` | Stroke-order animation and tracing (Hanzi Writer 3.7.3) |
| `sw.js` | Service worker that keeps the app available offline |
| `manifest.webmanifest`, `icons/` | What phones need to install it |
| `fonts/` | Noto Sans SC (a subset), Fredoka and Nunito Sans |
| `LICENSES.txt` | Licences for the fonts, stroke data, Hanzi Writer and Fluent Emoji |

There is no build step: the files are served as they are. When any file changes, update the cache name in `sw.js` so installed copies pick up the new version.

## Credits

Characters are drawn in Noto Sans SC. Stroke order and tracing use handwriting data from the Make Me a Hanzi project (Arphic Public License) with Hanzi Writer (MIT). Headings use Fredoka and body text Nunito Sans (SIL Open Font License). Full texts are in `LICENSES.txt`. The word pictures are built from Microsoft's Fluent Emoji (MIT). The 32 character pictures, stories and app code were written for this app.
