# Neon Cube — privacy policy

The privacy policy for the **Neon Cube** Android game, published as a static
page for Google Play and AdMob.

`index.html` is the whole site. It is deliberately a separate repository from
the game source, so that publishing it publicly can never expose the app's
signing keystore or credentials.

## Publishing it on GitHub Pages

From this directory, with the [GitHub CLI](https://cli.github.com) installed and
signed in (`gh auth login`):

```bash
git init -b main
git add .
git commit -m "Add Neon Cube privacy policy"
gh repo create neon-cube-privacy --public --source=. --push
gh api -X POST repos/:owner/neon-cube-privacy/pages -f "source[branch]=main" -f "source[path]=/"
```

Without the CLI, create an empty **public** repository named
`neon-cube-privacy` on github.com, then:

```bash
git init -b main
git add .
git commit -m "Add Neon Cube privacy policy"
git remote add origin https://github.com/<your-username>/neon-cube-privacy.git
git push -u origin main
```

and turn Pages on at **Settings → Pages → Source: Deploy from a branch →
`main` / `/ (root)`**.

The live URL is then:

```
https://<your-username>.github.io/neon-cube-privacy/
```

It takes a minute or two to go live on the first deploy. Confirm it loads in a
private browsing window — Google Play rejects a policy URL that requires a
login.

## Where the URL goes

1. **AdMob** → Privacy & messaging → GDPR message → privacy policy URL
2. **Play Console** → Store listing → Privacy policy
3. **Play Console** → App content → Data safety

## Keeping it accurate

The policy describes the app as of version 1.0.0: local `SharedPreferences`
storage only, Google AdMob rewarded ads, UMP consent, no analytics and no crash
reporting. If the app ever adds an SDK that collects data, update this page and
the date at the top of it before shipping that release.
