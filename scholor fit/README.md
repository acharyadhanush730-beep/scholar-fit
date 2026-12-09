# ScholarFit

ScholarFit is a small web app for organizing scholarship searches, profile details, document checklists, comparisons, and applications.

## Run locally

Install Node.js 20 or newer, then run:

```powershell
npm start
```

Open <http://127.0.0.1:3000>.

## Enable the AI assistant

The assistant uses an OpenAI-compatible chat-completions API. Configure the key on the server; do not put it in browser code or commit it:

```powershell
$env:AI_API_KEY = "your-provider-key"
$env:AI_MODEL = "gpt-4o-mini"
npm start
```

The default API base is `https://api.openai.com/v1`. To use another compatible provider, set `AI_BASE_URL` to its `/v1` base URL as well. The configured model must support image input to analyze screenshots. Requests include the recent conversation, the student's question, an optional screenshot, and relevant entries from the app's scholarship catalog. Profile data is not included.

Without `AI_API_KEY`, the app still runs, but the assistant reports that it is not configured. AI messages and screenshots are sent to the configured provider for a response and are not saved to the student's profile.

## Data and integrations

Profile details, checklist selections, comparisons, and tracker entries are saved in the current browser's local storage. This app does not connect to a student database, sign-in service, or official portal status API. Application statuses are student-reported.

### Scholarship application status

The [NSP student page](https://scholarships.gov.in/Students) directs students to sign in with their OTR ID and password to apply and check current application status. It also links payment tracking to [PFMS](https://pfms.nic.in/SitePages/KnowYourPayment_Dw_NewNew.aspx). The [Karnataka SSP page](https://ssp.karnataka.gov.in/) lists separate student login routes for pre-matric and post-matric applications.

The official pages reviewed do not publish an API for ScholarFit to retrieve individual application statuses. The tracker therefore links students to the relevant official portal and labels statuses they enter as student-reported; it does not scrape portals or handle student passwords.
