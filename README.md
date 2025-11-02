# JobPilot — LinkedIn Job Tracker Extension

**JobPilot** is an open-source Chrome extension that automatically tracks your job applications from LinkedIn and syncs them with your JobPilot dashboard — helping you stay organized, focused, and consistent in your job search.

---

## Features

- Detects and tracks **LinkedIn Easy Apply** and **External Apply** actions  
- Captures job title, company, and job URL automatically  
- Syncs job application data to your **JobPilot** account  
- Secure token-based authentication  
- Beautiful popup interface for quick token management  
- Lightweight, privacy-first, open-source  

---

## How It Works

1. The extension runs only on LinkedIn job pages (`linkedin.com/jobs/*`).
2. When you click **Easy Apply** or **Apply**, it extracts:
   - Job title  
   - Company name  
   - Job URL  
   - Application status (clicked/applied)
3. It sends this information securely to the **JobPilot backend API**.
4. The dashboard updates in real-time to reflect your latest job activity.

All processing happens **locally** in your browser — no hidden analytics or tracking scripts.

---

## Installation (Developer Mode)

1. **Clone this repository:**
   ```bash
   git clone https://github.com/shakoorfarhan/jobpilot-extension.git
   cd jobpilot-extension
   ```

2. Open **Google Chrome** and go to:
   ```
   chrome://extensions
   ```

3. Enable **Developer Mode** (top-right toggle).

4. Click **Load unpacked** and select the `jobpilot-extension` folder.

5. Click the **JobPilot icon** in your toolbar → Paste your **API token** from your JobPilot dashboard → Save.

Done!  
Now open LinkedIn and the extension will automatically track your job activity.

---

## Configuration

You can customize environment URLs via `config.js`:

```js
export const CONFIG = {
  BACKEND_BASE_URL: "https://jobpilot.services", // production API
  LOCAL_BASE_URL: "http://localhost:3000"        // local development
};
```

When building your own backend, replace the URLs accordingly.

---

## Project Structure

| File | Description |
|------|--------------|
| `manifest.json` | Chrome configuration and permissions |
| `content.js` | Injected script for tracking LinkedIn actions |
| `background.js` | Handles extension lifecycle and notifications |
| `popup.html` | UI for API token input |
| `popup.js` | Logic for saving token to Chrome storage |
| `config.js` | Backend URL configuration |

---

## Security & Transparency

- Communicates **only** with:
  - `https://jobpilot.services`
  - `https://www.linkedin.com`
- Your JobPilot token is stored **securely** in Chrome’s `storage.sync`
- The backend validates every request via the token → `401 Unauthorized` if invalid
- No personal data or browsing history is collected

> Even if someone forks this extension, they cannot view or alter your data without your valid JobPilot API token.

---

## Roadmap

- [ ] Add analytics dashboard (success rate, companies applied to, etc.)
- [ ] Support other job boards (Indeed, Wellfound)
- [ ] Publish to Chrome Web Store
- [ ] Add options UI for configurable backend URL

---

## Contributing

We welcome contributions!  
To contribute:
1. Fork this repo  
2. Create a new branch  
3. Commit your improvements  
4. Submit a pull request  

---

## License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2025 Farhan Shakoor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to use,
copy, modify, merge, publish, and distribute copies of the Software for
personal, educational, or research purposes only, subject to the following
conditions:

Commercial use, resale, or redistribution of the Software, in whole or in part,
is strictly prohibited without prior written permission from the author.

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Links

- **Web App:** [https://jobpilot.services](https://jobpilot.services)
- **GitHub:** [JobPilot Extension](https://github.com/shakoorfarhan/jobpilot-extension)
- **Author:** [Farhan Shakoor](https://www.linkedin.com/in/farhan-shakoor)

---

> “JobPilot helps you stay on track in your job hunt — because finding the right job shouldn’t feel like a guessing game.”
