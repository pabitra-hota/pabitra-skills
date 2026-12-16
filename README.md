# pabitra-skills

Claude Code marketplace with one plugin, `security-audit`. It tracks
https://github.com/cloudflare/security-audit-skill (folder `skills/security-audit`).
No files are copied into this repo. Claude Code fetches the folder from the
Cloudflare repo, so a new commit there reaches you on the next update.

## Install

    /plugin marketplace add YOUR-GITHUB-USERNAME/pabitra-skills
    /plugin install security-audit@pabitra-skills

## Auto-update

Add this to ~/.claude/settings.json:

    {
      "extraKnownMarketplaces": {
        "pabitra-skills": {
          "source": { "source": "github", "repo": "YOUR-GITHUB-USERNAME/pabitra-skills" },
          "autoUpdate": true
        }
      }
    }

Or open /plugin, go to Marketplaces, pick pabitra-skills and turn on auto-update.
Claude Code checks a random time after your first message in a session. When it
prints "Plugin updated", run /reload-plugins. The new version also loads on the
next launch.

## Update by hand

    /plugin marketplace update pabitra-skills
    /plugin update security-audit@pabitra-skills
