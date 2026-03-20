# Collaborative AI Workspace: Ariel & Aya

This guide outlines our workflow for using the **Gemini CLI** to collaborate on our fantasy tribute book.

## Workflow Principles
1. **Gemini as a Peer**: Use the CLI to brainstorm, draft, and critique chapters.
2. **Atomic Commits**: Commit changes frequently with descriptive messages.
3. **AI Code Review**: Use Gemini to review each other's Markdown files for tone, consistency, and lore accuracy.

## Gemini CLI Collaborative Commands
- **Reviewing Ariel's Work**: 
  `gemini "Review @Ariel_Chapter_1.md for pacing and suggest three ways to heighten the tension."`
- **Fact-Checking Lore**:
  `gemini "Does the event in @current_draft.md conflict with the timeline established in @LORE_BIBLE.md?"`
- **Merging Styles**:
  `gemini "Rewrite the dialogue in @Ariel_Input.md to match the voice of the protagonist in @Aya_Intro.md."`

## Staying Synced
Always `git pull` before starting a session and `git push` before closing your terminal.
