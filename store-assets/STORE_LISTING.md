SmartWatch Chrome Web Store Listing Draft

Title
SmartWatch

Short summary
Analyze the current YouTube video transcript against your goal with Gemini.

Single purpose
SmartWatch analyzes the transcript of the current YouTube watch page against a goal you enter and shows the result in the Chrome side panel.

Description
SmartWatch helps you decide whether a YouTube video is useful for your current goal.

Open a YouTube watch page and open SmartWatch. The extension prepares the video's accessible transcript or captions locally and temporarily caches the prepared transcript in Chrome session storage. Enter a goal and click Analyze to send the transcript and your current goal directly to Google Gemini using your own API key. The returned analysis appears in Chrome's side panel.

Main features:
- Analyze the current YouTube video against a goal you enter.
- Get a relevance score, useful insights, next steps, and caveats.
- Prepare and reuse the transcript before analysis.
- Use your own Gemini API key.
- Choose a Gemini model preset or enter a custom model string.
- Customize the analysis prompt template.

Data handling:
- Your Gemini API key, saved goal, selected model, and custom prompt template are stored locally in Chrome extension storage.
- Prepared transcripts are cached locally for up to one hour and cleared with the browser session.
- Only the current transcript and goal are sent to Google Gemini after you click Analyze.
- SmartWatch has no developer-operated backend and does not sell data or use it for advertising.

SmartWatch works only on YouTube watch pages with accessible transcript or caption data.

AI output may be inaccurate, incomplete, biased, or misleading. Review the generated analysis before relying on it. SmartWatch does not provide legal, medical, financial, compliance, safety, or other professional advice.

Privacy practices — permission justifications

- `storage`: Stores the Gemini API key, selected model, saved goal, and custom prompt template locally, and keeps prepared transcripts in browser-session storage for short-term reuse.
- `scripting`: Injects the packaged content script when needed so transcript extraction can run on the current YouTube watch page.
- `sidePanel`: Displays the SmartWatch interface and analysis results in Chrome's side panel.
- `webNavigation`: Detects YouTube in-page navigation so SmartWatch can prepare the transcript for the newly selected video.
- `https://www.youtube.com/*`: Limits video detection and transcript extraction to standard YouTube pages.

Privacy practices — data handling

Do not declare that SmartWatch handles no user data. Disclose these categories in the dashboard:

- Authentication information: the user's Gemini API key is stored locally and used only to authenticate requests sent directly to Google Gemini.
- User-provided content: the saved goal and custom prompt template are stored locally; only the current goal is sent to Gemini after the user clicks Analyze.
- Web browsing activity: SmartWatch checks whether the active tab is a supported YouTube watch page and reads its URL/video ID only for the extension's user-facing analysis feature.
- Website content: the current video's transcript is prepared and cached locally, then sent to Gemini only after the user clicks Analyze.

Certify that the data is used only for SmartWatch's single purpose, is not sold, is not used for advertising, is not transferred for unrelated purposes, and is not used for creditworthiness or lending. SmartWatch has no developer-operated backend and does not allow the developer to read this data.

Remote code declaration

Select `No, I am not using remote code.` SmartWatch calls YouTube and Google Gemini APIs over HTTPS but does not download or execute remotely hosted extension code.

Privacy policy URL

https://github.com/Evanthel/smartwatch-youtube-analyzer/blob/main/PRIVACY.md
