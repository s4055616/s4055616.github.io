# s4055616.github.io

Public GitHub Pages site. Exists so Heirloom Cookbook can have a public privacy
policy URL for TestFlight external testing **without making the app repo public**.

## privacy.html is a COPY, not the original

The canonical file is `docs/privacy.html` in the private `Heirloom` repo, where it
sits next to the code it describes. That placement is deliberate: the policy makes
claims that only stay true while the code does — most fragile is the line saying
Heirloom collects no device push tokens, which holds only because `src/lib/push.ts`
never imports `expo-notifications`. Migration 014 already has the database half, so
that claim goes stale the moment push ships.

**On any edit: change the Heirloom copy first, then copy it here.** The two are
kept byte-identical so drift is a plain `diff`:

```
diff ~/Documents/GitHub/Heirloom/docs/privacy.html privacy.html
```

Do not add so much as a comment to the copy — that is what keeps the diff meaningful.

## Checking the live URL

Apple's Beta App Review rejects a privacy policy URL that does not resolve, so
confirm the deployed page matches before submitting:

```
curl -s https://s4055616.github.io/privacy.html | diff - privacy.html && echo "live page matches"
```
