<p align="center"><img src="docs/banner.svg" alt="Punched card for pabitra-skills: Claude Code marketplace for security audits" width="640"></p>

A Claude Code marketplace with one plugin, `security-audit`. It points to [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (folder `skills/security-audit`). No files are copied here: Claude Code fetches the folder from Cloudflare's repo, so a new commit there reaches you on the next update.

## Install

Run these inside Claude Code:

```text
/plugin marketplace add pabitra-hota/pabitra-skills
/plugin install security-audit@pabitra-skills
```

## Update automatically

Add this to `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "pabitra-skills": {
      "source": { "source": "github", "repo": "pabitra-hota/pabitra-skills" },
      "autoUpdate": true
    }
  }
}
```

You can also open `/plugin`, go to Marketplaces, pick pabitra-skills and turn on auto-update. Claude Code checks at a random time after your first message in a session. When it prints "Plugin updated", run `/reload-plugins`. The new version also loads on the next launch.

## Update by hand

```text
/plugin marketplace update pabitra-skills
/plugin update security-audit@pabitra-skills
```

## License

The marketplace file in this repo is [MIT](LICENSE). The security-audit skill belongs to Cloudflare and follows the license in its own repo.
