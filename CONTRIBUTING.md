# Making a change

Every repository here works the same way, for people and AI agents alike:

1. Read the repository's `AGENTS.md` first (or its README if there isn't one). It says what never to touch, how to test and how changes ship.
2. Branch off an up-to-date default branch. Never push to it directly.
3. Keep the change small and run the repository's checks before you push.
4. Open a pull request and fill in the template: what changed, how it was tested, the risk.
5. It merges (squash) when the required checks pass and a code owner (`.github/CODEOWNERS`) approves.

Never commit a secret, a password or personal data. Every pull request is scanned for secrets; if one slips in, removing it isn't enough: it must be rotated.
