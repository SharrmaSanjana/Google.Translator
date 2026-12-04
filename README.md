# Google.Translator

A small desktop translator built with Python and Tkinter. Type or paste text, choose the two languages, press **Translate**.

## How it works

1. Type or paste text into **Source Text**.
2. Pick the source language and the destination language from the two drop-down lists. Every language that `googletrans` knows is listed.
3. Press **Translate**. The result appears in **Destination Text**.

## Run it

```
pip install googletrans
python Translator.py
```

Tkinter comes with Python. An internet connection is needed.

## Notes

- Translation is done by the [`googletrans`](https://pypi.org/project/googletrans/) package, an unofficial wrapper around Google Translate. It can stop working when Google changes its service.
- The default pair in code is English to Hindi.

Built with Python, Tkinter and googletrans. Part of my early learning projects.
