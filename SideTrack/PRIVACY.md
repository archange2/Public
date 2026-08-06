# SideTrack Privacy Policy

Last updated: August 6, 2026

SideTrack is a Chrome extension that helps users create side conversations from selected text on supported AI chatbot websites.

This policy explains what SideTrack handles, why it handles it, and where that data goes.

## Supported Websites

SideTrack currently supports:

- ChatGPT at `https://chatgpt.com`
- Claude at `https://claude.ai`
- Gemini at `https://gemini.google.com`

## Data SideTrack Handles

SideTrack may handle the following data when you use the extension:

- Selected text from a supported chatbot page
- Visible page text needed to identify and restore the selected source highlight
- The source page URL for the supported chatbot page where you created a sidetrack
- Target chatbot provider, such as ChatGPT, Claude, or Gemini
- Local sidetrack state, such as whether a popup is open, minimized, backgrounded, restored, or closed
- Local settings, such as whether SideTrack should only fill prompts or fill and submit them
- Highlight anchor information used to restore active highlights after a page reload

SideTrack does not collect general browsing history. It only stores source page information for supported chatbot pages where you actively create a sidetrack.

## How SideTrack Uses Data

SideTrack uses this data to provide its extension features:

- Create an "Explain This" prompt from selected text
- Create a "Second Opinion" prompt for another supported chatbot
- Open a separate chatbot popup window
- Fill the generated prompt into the target chatbot page
- Submit the prompt automatically if you enabled that setting
- Highlight the original selected text on the source page
- Show a restore marker when a sidetrack popup is minimized or behind another window
- Restore active highlights after the source page reloads when the original text can still be matched

## Local Storage

SideTrack stores settings and sidetrack metadata locally using Chrome extension storage.

This local data may include selected text, source page URL, target chatbot provider, popup window state, timestamps, and highlight anchor information.

SideTrack does not operate a SideTrack backend server for this data.

## Third-Party Chatbot Services

SideTrack opens the real chatbot websites, such as ChatGPT, Claude, and Gemini, using your existing browser session.

When SideTrack fills selected text into a chatbot prompt, that text is placed into the target chatbot website. If auto-submit is enabled, the prompt is submitted to that chatbot provider.

Once text is submitted to ChatGPT, Claude, or Gemini, that provider's own terms and privacy policy apply.

SideTrack does not control how those third-party chatbot providers process submitted prompts.

## Data SideTrack Does Not Collect

SideTrack does not intentionally collect:

- Names, addresses, email addresses, ages, or identification numbers
- Passwords, credentials, cookies, authentication tokens, security questions, or PINs
- Credit card numbers, payment details, credit ratings, or financial statements
- Health records, diagnoses, symptoms, procedures, or biometric health data
- GPS coordinates or precise location
- General browsing history across the web
- Keystroke logs
- Mouse movement logs
- Network traffic logs

## Data Sharing

SideTrack does not sell user data.

SideTrack does not send user data to a SideTrack server.

SideTrack does not share user data with advertisers or data brokers.

Selected text may be sent to a supported chatbot provider only when you use SideTrack to fill or submit a prompt into that provider's website.

## Remote Code

SideTrack does not load remote extension code.

The extension's scripts are packaged with the extension. SideTrack opens supported chatbot websites and injects packaged extension code only for the user-facing extension features.

## Security

SideTrack is designed to request only the permissions needed for its supported features.

SideTrack does not ask for your chatbot passwords or API keys.

You should review any generated prompt before submission if you do not want selected text to be sent to a chatbot provider.

## Changes to This Policy

This policy may be updated when SideTrack changes its behavior, supported features, or data handling.

The "Last updated" date at the top of this page will be changed when the policy is updated.

