# ZestDoc website

The website for the ZestDoc Android app: a home page, the privacy policy, credits and support. Plain HTML and CSS. There is no build step, no JavaScript and no external requests.

This repository holds the website only. The app's code is in a separate, private repository.

## Before you publish: fill in 3 placeholders

| Placeholder | Replace with | Where it appears |
|---|---|---|
| `YOUR_NAME` | The developer name you use on Google Play | Footer of every page, privacy policy |
| `YOUR_EMAIL` | The public support email | Privacy policy, support page |
| `YOUR_PLAY_STORE_LINK` | Your app's Play Store link (later) | A comment in `index.html` |

From this folder, on Linux or macOS:

```
grep -rl YOUR_NAME . | xargs sed -i 's/YOUR_NAME/Your Real Name/g'
grep -rl YOUR_EMAIL . | xargs sed -i 's/YOUR_EMAIL/you@example.com/g'
```

(On macOS use `sed -i ''` instead of `sed -i`.) Or use your editor's find and replace across all files. Check with `grep -r "YOUR_" .` that nothing is left, except the Play Store comment, which you fill in when the app is live.

## Publish with GitHub Pages

1. Create a new **public** repository (for example `zestdoc-site`) and upload these files to its root.
2. Go to **Settings, Pages**. Under Build and deployment, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the site is live at `https://YOURNAME.github.io/zestdoc-site/`.
4. In Play Console, use `https://YOURNAME.github.io/zestdoc-site/privacy/` as the privacy policy link.

Naming the repository `YOURNAME.github.io` instead gives the shorter address `https://YOURNAME.github.io/`.

## Keep the policy true

The privacy policy says the app has no internet permission and collects no data. If you ever add a feature that uses the internet, update `privacy/index.html` and the Play Console Data safety answers first.

## When the app is live on Google Play

In `index.html`, replace the "Coming soon to Google Play" span with a link to your app. Follow Google's rules if you want to use the official badge image.
