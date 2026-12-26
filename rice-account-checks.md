# Things to check about the Rice Claude accounts

Written 24 December 2026, for MGMT 675, Spring 2027.

Each item is a setting that Anthropic's documentation says an organization controls on an Enterprise plan. The current Rice setting is unknown for every item. Where the documentation names the place of the setting, the item gives it. An owner of the Rice organization can see these settings; a student or instructor account cannot.

## Code mode

1. [ ] Check that the student seat includes Claude Code. Without it, the Code tab, claude.ai/code and the Code tab of the phone app do not work.
2. [ ] Check that Claude Code in the desktop app is allowed. Setting: "Desktop", in the Claude Code admin settings (claude.ai/admin-settings/claude-code).
3. [ ] Check that cloud sessions are allowed. Setting: "Cloud sessions", in the Claude Code admin settings. If Rice uses custom roles, the role also needs the cloud sessions permission (Organization settings > Roles). Zero Data Retention, customer-managed encryption keys and the HIPAA configuration block cloud sessions.
4. [ ] Check that an owner has turned on the GitHub connector (Organization settings > Connectors). A cloud session cannot connect to GitHub in the browser until this is on.
5. [ ] Check that an owner has turned on Remote Control. Setting: "Remote Control", in the Claude Code admin settings. If Rice uses custom roles, the role also needs the "Claude Code remote control" permission.
6. [ ] Check whether Rice requires trusted devices (Organization settings > Capabilities > Remote sessions, "Require trusted devices"). If it does, each phone and browser must enroll before it can reach a Remote Control session.
7. [ ] Check whether Rice restricts the Claude phone apps. An organization can block them, and then the Code tab of the phone app is not available.
8. [ ] Check which permission modes students see. Manual is the default on Enterprise. An organization can turn off Auto and Bypass permissions.
9. [ ] Check which models students can pick, and what the usage limits are. The Enterprise default model is Opus 5.5. It is not confirmed that Fable is in the model picker.
10. [ ] Check whether "Preview your app" works in a Cloud session in the Code tab. The documentation describes it for Local sessions and does not say for Cloud sessions. If it works, a student can preview a FastAPI app without Python on their computer.

## Claude mode

11. [ ] Check that students see the merged Claude mode, with "Add folder" in Claude Desktop. Enterprise administrators manage the move to the merged experience.
12. [ ] Check whether memory is on (Organization settings > Capabilities). In an organization created before 31 October 2026, memory starts off until each member turns it on.
13. [ ] Check which connectors are enabled, for example Google Drive, Gmail and Calendar.
14. [ ] Check that students can upload a skill under Customize.
15. [ ] Check the policy on publishing and sharing artifacts. Deck 1 says that it is under review.

## Browsers in Claude mode

All four settings are under Organization settings > Capabilities.

16. [ ] Check that the built-in browser is on ("Built-in browser"), and whether cookie import is on ("Import cookies from other browsers"). On Enterprise, both are on unless an owner turned them off.
17. [ ] Check whether Claude in Chrome is on ("Claude in Chrome", under "Browser access"), and whether students can install the extension.
18. [ ] Check the site permissions list ("Manage site permissions") for the sites planned for class, for example library.rice.edu. The allowlist and the blocklist apply to both browsers.
19. [ ] Check the setting for one-time sign-in codes ("One-time sign-in codes"). On Enterprise it is off now. It turns on by default on 19 January 2027 unless an owner selects "Keep disabled" before 18 January 2027.

The cloud browser is on Pro, Max and Ultra plans only, so there is nothing to check for it on the Rice account.

## December 2026 releases

20. [ ] Check whether Quick write appears in Claude Desktop. Anthropic lists it for Free, Pro, Max and Ultra plans only. It may also be absent on a Rice-managed computer.
21. [ ] Check whether Rice has private beta access to Claude Duet. Enterprise plans get it only on request.

OpenAI Skydive needs a ChatGPT Pro or Business Premium plan, not a Rice Claude account, so it is not on this list.

## Sign-in

22. [ ] Check that the steps on the "Signing in" slide of deck 1 still match what a student sees, including the "Continue with SSO" button and the account dropdown at the bottom left of the sidebar.

## Network access for code in Claude mode

23. [ ] Check the network setting for code that Claude runs in Claude mode (Organization settings > Capabilities, "Allow network egress" and "Domain allowlist"). On Enterprise the default is egress off. Then a command can reach only Anthropic's own hosts, so Claude cannot install a package, call an outside API, or use the CLI of an outside service. The other values are "None" plus a list of added domains, "Package managers only", and "All domains".

## Dictation and voice

24. [ ] Check that the microphone button works in the Code tab on a Rice account. An organization policy can turn voice dictation off, and Anthropic lists voice among the features that are off by default.
25. [ ] Check what the sound-wave button does on a Rice account. Voice mode is on all plans in Claude mode, but giving Claude a task by voice is not available on Enterprise. In Code mode, voice calls ("Talk to Claude") are in beta on Pro, Max, Ultra and Team plans, and Enterprise is not listed.

## Not a Rice setting, but related

- Ask the library what the Rice publisher licenses allow before Claude downloads papers through library.rice.edu. Publisher licenses often forbid automated or bulk downloading.

## Sources

- [Use Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md)
- [Get started with Claude Code in the cloud](https://code.claude.com/docs/en/web-quickstart.md)
- [Claude Code on mobile](https://code.claude.com/docs/en/mobile.md)
- [Remote Control](https://code.claude.com/docs/en/remote-control.md)
- [Claude Code desktop application](https://code.claude.com/docs/en/desktop.md)
- [Claude Code model configuration](https://code.claude.com/docs/en/model-config.md)
- [Claude Cowork and chat are one Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)
- [Set up the unified Claude experience for an Enterprise organization](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization)
- [Use Claude's chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [Use the built-in browser in Claude Cowork](https://support.claude.com/en/articles/16607400-use-the-built-in-browser-in-claude-cowork)
- [Set up browser use in Claude Cowork for Team and Enterprise plans](https://support.claude.com/en/articles/16635803-set-up-browser-use-in-claude-cowork-for-team-and-enterprise-plans)
- [Create and edit files with Claude](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)
- [Network access for shell commands](https://claude.com/docs/cowork/guide/network-access)
- [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments.md)
- [Voice dictation in Claude Code](https://code.claude.com/docs/en/voice-dictation)
- [Use voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)
- [Claude Code power user tips](https://support.claude.com/en/articles/14554000-claude-code-power-user-tips)
- [Use the cloud browser in Claude](https://support.claude.com/en/articles/18442783-use-the-cloud-browser-in-claude)
- [Use quick write in Claude Desktop](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop)
- [Get started with Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)
- [What are artifacts and how do I use them](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
