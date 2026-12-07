PROJECT CLOVER v0.2 — MEMORY PROTOTYPE

WHAT'S NEW
- Dark fantasy / elegant visual direction.
- SpicyChat-inspired character library and chat organization.
- Per-character memory mode: automatic + manual, manual only, automatic only, or off.
- Manual memories: editable one-per-line facts for each character.
- Editable story summary field per character.
- Memory instructions per character.
- Memory Library screen to review each character's separate memory space.
- Chat screen shows which participating characters have memory enabled.
- Attempts migration from v0.1 localStorage key to v0.2 on first launch.

WHAT WORKS
- Character and persona creation/editing/deletion.
- Individual and group story creation.
- User messages saved locally.
- Character JSON import/export (basic Character Card V2-shaped export; broad third-party compatibility still needs testing).
- Full JSON backup/restore.
- Per-character memory preferences and manual memory storage.
- Offline app-shell cache after first successful online load.

WHAT DOES NOT WORK YET
- No AI response generation.
- No automatic AI memory summarization or retrieval. Summary text is manually editable until local inference is integrated.
- No semantic search, vector database, or true long-term memory retrieval.
- No model download/activation yet.
- No guarantee every third-party character card format imports perfectly.

IMPORTANT DATA NOTES
- This app stores data in localStorage on the current browser/device.
- It does not upload chat content to an AI server.
- Export backups regularly.
- Clearing Safari website data can erase local data.
- Avoid Private Browsing for your main installation.
- Public hosting exposes app source, not the local data stored in browser storage.

INSTALL
1. Create a free GitHub account.
2. Create a PUBLIC repository named project-clover.
3. Upload index.html, styles.css, app.js, manifest.webmanifest and sw.js to repository root.
4. Settings > Pages > Deploy from a branch > main > /(root) > Save.
5. Open the HTTPS Pages address in Safari.
6. Share > Add to Home Screen; enable Open as Web App if offered.
7. Open once online, create a test character and export a backup.
8. Test reopening offline.

NEXT
Implement a WebGPU/WebAssembly capability diagnostic and connect a compatible local inference runtime/model. Automatic memory must only be labelled automatic after a local model actually generates and updates summaries.
