# AGENTS.md

The front page of Sente's GitHub organisation: GitHub shows
`profile/README.md` of the public repository `sente-os/.github` on
`github.com/sente-os`. This file is for anyone changing it, human or agent.

## Layout

```
profile/README.md    the page: the banner, the apps, how to install them
profile/banner.jpg   the banner, 1200 by 630 at twice its size
```

A `CONTRIBUTING.md`, `SECURITY.md` or issue template at this repository's
root would become the default of every repository in the organisation that
has none of its own; there are none today.

## Changes

Work lands on `main` directly, without a pull request: its owner pushes
`main`, which publishes it.

## Rules that must hold

- **The page says what the website says**: Sente's line, in the banner, and
  its description, word for word. Why: a pitch told several ways is told
  wrong in all but one.
- **An app's row is its GitHub description, word for word.** Symptom: a row
  that differs from `gh repo view`'s description.
- **The apps are Sente's own, released, that a visitor installs for themselves.**
  Another's app we bring is not listed, a game of Games' is found in Games, and
  a library or a tool of ours is not promoted.
- **The banner is the website's**, `src/assets/profiles/banner.png` there, as a JPEG,
  and is never edited here.
