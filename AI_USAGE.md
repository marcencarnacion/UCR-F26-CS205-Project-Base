# AI Usage

## Tools used

GitHub Copilot in VS Code was used as an AI coding assistant.

## How we used them

We used AI assistance to plan the feature work, implement features, debug issues, and review code. We checked and revised generated changes rather than accepting them without review.

## Our workflow

We used one branch and pull request per feature, attached relevant files as context for AI-assisted work, ran `npm run build`, and manually tested changes before merging.

## Problems we found in AI-generated code and fixed

- Navigation buttons had been duplicated instead of sharing the common navigation.
- Validation logic was duplicated in four places; it was consolidated.
- Mood imports were not validated.
- Adding and deleting mood entries could use stale state.
- The file picker could open on page load without a user click.
- Unnecessary defensive code obscured the main logic.
- Some UI text was outdated.
- Demo data did not show meaningful correlations; its generated tracker entries were updated to have relationships suitable for exploring the insights.

## Security review

We validate data at import boundaries, including mood entries. `npm audit fix` fixed 10 of 12 reported vulnerabilities. The remaining two affect the development server and require a breaking upgrade to Vite 8, so we left them unresolved intentionally.

## Limitations

There is no backend or multi-device sync. Automatic file saving is only available in Chromium-based browsers that support the File System Access API.
