# Using Swiss TPH provided Skills in ChatGPT and Claude

This document explains how to use **Swiss TPH-provided skills** in ChatGPT and Claude **for users with a Swiss TPH AI subscription**.

**Please follow the instructions below for the application you are using.**

Want to know more about skills? Please refer to [AI literacy training 3](https://swisstph.sharepoint.com/sites/KnowledgeHub/Freigegebene%20Dokumente/Forms/AllItems.aspx?FolderCTID=0x012000CB3B95C5A99C60469B125693FF77E02D&id=%2Fsites%2FKnowledgeHub%2FFreigegebene%20Dokumente%2FAI%20at%20SwissTPH%2FAI%20Literacy%20Workshops%202026%2FWorkshop%203%20Using%20skills%20and%20agents%20to%20boost%20your%20AI%20use).



## 🌐 ChatGPT Web

**No installation required.** Swiss TPH-provided skills are **already available** in your ChatGPT web account.

1. Open [ChatGPT](https://chatgpt.com/).
2. Type **@** in the chat and select the skill you want to use, like `@swisstph-slides Create a 5-slide presentation summarising https://www.swisstph.ch/en/`.



## 💻 ChatGPT Desktop App (Windows)

**Manual installation from the web is required.**

1. Open [ChatGPT](https://chatgpt.com/).

2. In the sidebar, go to `Plugins` → `Swiss TPH` -> add the `Swiss TPH AI Toolkit`.

3. Use skills inside the Toolkit by `@Swiss TPH AI Toolkit`, like `Use the swisstph-slides skill in @Swiss TPH AI Toolkit to create a 5-slide presentation summarising https://www.swisstph.ch/en/`.




## 🌐 Claude Web

**Skills need to be added to your account first.**

1. Open [Claude](https://claude.ai/) and go to **Customize** sidebar, then search for the skill you need.
2. Add the Swiss TPH-provided skills using **three-dot (···)**.
3. Use skills by typing `/` followed by the skill name in your chat, like `/swisstph-slides Create a 5-slide presentation summarising https://www.swisstph.ch/en/`.



## 💻 Claude Desktop App (Windows)

**Skills need to be added to your account first.**

1. Open Claude and go to **Customize** sidebar, then search for the skill you need.
2. Add the Swiss TPH-provided skills using **three-dot (···)**.
3. Use skills by typing **/** followed by the skill name in your chat, like `/swisstph-slides Create a 5-slide presentation summarising https://www.swisstph.ch/en/`.



## Codex or Claude Code (CLI users)

1. **Download the skill.** Open the skill's page in Claude or ChatGPT, click the **⋯** (three dots in upper right) menu and choose **Download**. You get either a `.zip` file (ChatGPT) or a `.skill` file (Claude).

2. **Unzip it.**

   - **`.zip` (ChatGPT):** extract with right-click.
   - **`.skill` (Claude):** a `.skill` file is a zip file with a different ending. Rename it from `swisstph-design.skill` to `swisstph-design.zip` and unzip it the same way.

3. **Move the unzipped folder into your personal skills folder** (`~` is your home folder):

   | Tool        | Put the skill folder here                                    |
   | ----------- | ------------------------------------------------------------ |
   | Codex       | `~/.codex/skills/`→ e.g. `~/.codex/skills/swisstph-design/`  |
   | Claude Code | `~/.claude/skills/` → e.g. `~/.claude/skills/swisstph-design/` |

   On Windows, the home directory is `C:\Users\<you>\`. If the `skills` folder doesn't exist yet, create it.

4. **Use the skill**: use with `/` in Claude Code or `@` in Codex.