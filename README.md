Abol Tabol Court — The Supreme Court of Nonsense
An interactive Bengali-English courtroom comedy game where everyday habits become extraordinary crimes. Enter a fictional royal courtroom, face absurd charges, present your defence, and receive a wonderfully unreasonable verdict.
আপনার ছোট্ট অপরাধ, আমাদের বিশাল বিচার!

Project overview
Abol Tabol Court is inspired by Bengali nonsense literature, theatrical courtroom comedy, and Bengali folk-art aesthetics. Its central character is Justice Hojoborolo Ray, a ridiculously serious judge presiding over the Supreme Court of Nonsense.

The experience combines a dark royal-court visual theme, golden accents, expressive puppet-style characters, fictional laws, humorous dialogue, and interactive trial proceedings.
Features
The current implementation includes:
- Courtroom interface with Courtroom, Hall of Shame, and Statute Book navigation.
- Four courtroom characters: Justice Hojoborolo Ray, the announcer, the bailiff, and the defendant.
- Character presentation and reactions using SVG artwork and CSS-based speaking/mood effects.
- Interactive trial flow: entry, case form, announcement, defence, verdict, and certificate.
- Absurd crime engine that matches confession text against fictional laws and generates charges.
- Defence and jury choices that influence the outcome of a trial.
- Hall of Shame for viewing previous cases saved in browser localStorage.
- Statute Book containing fictional laws and ways to start a trial.
- Downloadable PNG certificate and copyable verdict text.
- Sound effects and background audio generated with the Web Audio API.
- Browser speech synthesis for spoken dialogue where supported.
Audio implementation note
The current source uses browser speech synthesis and Web Audio API effects. Locally generated character MP3 clips can be added as a future enhancement. Do not assume ElevenLabs playback is already integrated unless the relevant audio files and playback code have been added and tested.
Tech stack
This is currently a lightweight, dependency-free front-end project:
- HTML5
- CSS3
- Vanilla JavaScript
- SVG artwork
- Web Audio API
- Web Speech API (SpeechSynthesis, where supported)
- Browser localStorage
- HTML Canvas for certificate generation
No framework, package manager, backend, or build step is required for the current version.
Project structure
abol-tabol-court/
├── index.html          # Application entry point and page structure
├── style.css           # Layout, theme, responsive styles and animations
├── function.js         # Trial flow, crime engine, audio, verdicts and archive
├── assets/             # Optional local assets, such as audio and fonts
│   ├── audio/
│   │   ├── judge/
│   │   ├── announcer/
│   │   ├── bailiff/
│   │   └── defendant/
│   └── fonts/
├── README.md
└── .gitignore
The assets/ directories are suggested locations for future local assets. Keep file names and paths consistent with references in the code. Do not add empty placeholder files just to match this example.
Run locally
Option 1: Open directly
1. Clone or download this repository.
2. Open the project folder.
3. Double-click index.html, or open it in a modern browser.
Option 2: Use a local development server
A local server is useful for more consistent browser behaviour while testing.

If Python is installed, open a terminal in the project folder and run:
python -m http.server 8000
Then visit http://localhost:8000 in your browser. Stop the server with Ctrl+C.
Browser compatibility
Use a recent version of Chrome, Edge, Firefox, or Safari. Speech synthesis voices and audio behaviour vary by browser and operating system. The browser may require a user interaction before audio can start.

The current HTML loads some fonts from Google Fonts. Those fonts may not load without an internet connection. For a fully offline presentation, bundle appropriately licensed font files locally and update the font declarations in index.html and style.css.
Data and privacy
- Previous trial records are stored in the browser's local storage on the device and browser used.
- The current project does not require a project backend or account.
- Clearing browser site data may remove saved trial records.
- Do not commit private credentials, API keys, personal data, or unlicensed assets to this repository.
Development workflow
Keep one project folder and one Git repository. Improve the existing files incrementally rather than creating a separate project folder for every milestone.

Suggested milestones:
1. Project foundation
2. Courtroom interface and navigation
3. Character puppet system
4. Character animations and reactions
5. Dialogue and voice system
6. Courtroom choreography
7. Dynamic crime-processing engine
8. Verdict, archive, and certificate
9. Final integration and offline optimisation
After each meaningful change:
1. Run the project and test the affected flow.
2. Check the browser console for errors.
3. Test the complete trial flow when practical.
4. Commit the working change with a clear message.
Example commit messages:
chore: initialise project foundation
feat: build courtroom interface and navigation
feat: implement character puppet system
feat: add expressive character animations
feat: improve dialogue and audio handling
feat: refine crime processing and verdict logic
feat: improve archive and certificate generation
chore: optimise offline compatibility
If milestones are reconstructed from a later implementation, describe them honestly as reconstructed checkpoints. Do not backdate commits or present them as original historical snapshots.
Testing checklist
Before sharing or presenting the project, check:
- [ ] The application opens without console errors.
- [ ] The navigation tabs work.
- [ ] A user can start and complete a trial.
- [ ] Crime matching returns a sensible result for different inputs.
- [ ] All defence and jury choices produce an intentional outcome.
- [ ] Character dialogue and audio controls behave as expected.
- [ ] The Hall of Shame persists records after a page refresh.
- [ ] The Statute Book can start a trial.
- [ ] The certificate downloads and displays long names and Bengali text correctly.
- [ ] The layout remains usable on mobile and desktop.
- [ ] Missing audio or blocked browser speech does not prevent the trial from completing.
- [ ] Offline behaviour has been tested, including fonts and any locally stored media.
Contributing
For changes, preserve existing working features and keep the project lightweight. Prefer clear, focused commits. Explain any substantial architectural change before replacing the current implementation.
Credits and acknowledgements
Created as a Bengali courtroom-comedy project inspired by the spirit of Bengali nonsense literature and folk-art storytelling.

Use third-party fonts, illustrations, sound effects, and other assets in accordance with their respective licences. Add attribution here when required by an asset's licence.
Abol Tabol Court — The Supreme Court of Nonsense
Calcutta Bench