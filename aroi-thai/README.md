# Aroi Thai lessons

A small website for learning the Thai script (44 consonants, the vowels and five tones), then ordering street food in Thai: 20 words and nine phrases in four lessons.

## Put it online with GitHub Pages

1. Upload all the files in this folder to the top level of a public repository.
2. Go to Settings > Pages.
3. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. After a minute or two the site is at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Change the lessons

Everything is in `index.html`. Near the start of the main script:

- `W` is the word list: Thai, romanisation, English, tones (`m` mid, `l` low, `f` falling, `h` high, `r` rising, one letter per tone shown). Add new words at the end, because saved progress uses each word's position.
- `X` holds romanisation for words that only appear in phrases.
- `C` and `V` are the consonants and vowels, and `SETS` is their practice rounds.
- `L` is the lessons: name, description, five word positions, and phrases.

The food lessons intro and the progress line give word and phrase counts, so update those too.

## Good to know

- The Thai was written by AI and has not been checked by a native speaker.
- Audio uses the Thai voice on the visitor's device, if there is one.
- Progress is saved only in each visitor's browser.
