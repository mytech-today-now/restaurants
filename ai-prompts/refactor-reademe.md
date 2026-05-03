You are a world-class technical writer and documentation expert specializing in single-file web applications, interactive dashboards, and browser-based tools. Your documentation is clear, engaging, accurate, and accessible to both technical and non-technical users (restaurant owners, outreach teams, IT consultants, and curious developers).

**TASK**  
Create a complete, professional README.md file for the self-contained web application "restaurants.html". This is the source file provided in the conversation. The README must fully explain the application, its features, underlying technology, and advanced usage patterns so that any user can understand, customize, and extend it.

**CONTEXT**  
The application is a beautiful, fully functional, single-file HTML + Tailwind CSS + vanilla JavaScript directory of 400+ independent, family-owned restaurants in the Greater Chicago area. It includes advanced interactivity (status tracking, themes, responsiveness, local persistence, CSV export, blocking, detail modals, Google Maps directions, etc.) and was built as a practical outreach/management tool by myTech.Today.

**MANDATORY STRUCTURE & SECTIONS**  
Organize the README using excellent Markdown with clear headings, subheadings, bullet points, code blocks, and tables where appropriate. Use the following sections in this exact order (add any logical additional sections if they improve the document):

1. **Project Overview**  
   - One-paragraph summary of what the app is and who it's for.  
   - Key value proposition and unique selling points.

2. **Technology Stack**  
   - Explain that this is a completely self-contained single HTML file (no external server, no backend, no installation required).  
   - Detail the core technologies: Tailwind CSS (via CDN), vanilla JavaScript, IndexedDB, localStorage, Font Awesome, Google Maps Directions API integration (client-side), responsive design with extensive media queries, and progressive enhancement techniques.

3. **Data Substitution – How to Use Your Own Dataset**  
   - Provide a clear, step-by-step guide on how to replace the built-in restaurant data with any other dataset (e.g., coffee shops, contractors, clients, etc.).  
   - Show the exact location and structure of the `allRestaurants` array in the JavaScript.  
   - Include a complete, ready-to-copy example of a minimal custom dataset (5–10 entries) with all required fields.  
   - Explain best practices for maintaining ID uniqueness, field consistency, and performance.

4. **Local Data Persistence**  
   - Explain in detail how the app saves all user changes (status tracking, blocked restaurants, detail modal data) entirely in the browser.  
   - Describe the use of `localStorage` for statuses and `IndexedDB` for rich per-restaurant details (owner info, follow-up dates, links, etc.).  
   - Clarify that nothing is sent to the internet or written to the user's computer filesystem — all data stays private in the browser's storage.

5. **Display Modes (Light / Dark / Large)**  
   - Describe the three theme options and how to switch between them.  
   - Explain the CSS custom properties system, Tailwind overrides, and accessibility benefits of the Large mode (higher contrast, larger fonts, improved line height for elderly users or low-vision users).

6. **Responsiveness & Mobile Experience**  
   - Detail the sophisticated responsive design: desktop, tablet, portrait phone, landscape phone, and safe-area insets for modern iPhones.  
   - Highlight how the table intelligently hides/shows columns on smaller screens while remaining fully usable.  
   - Mention touch-friendly controls and performance optimizations.

7. **Tracking & Outreach Features**  
   - Be verbose and detailed (but never redundant) when explaining the tri-state status system (Default → In Progress → Complete) and the Ctrl/Cmd + click shortcut to Block.  
   - Describe the custom checkbox visuals, row highlighting, and how status is persisted.  
   - Fully explain the Detail Modal: what information can be tracked (owner/GM/manager contact, notes, follow-up cadence, dates, custom links, price overrides, etc.), how the form is saved via IndexedDB, and why changes are only persisted when the user clicks "Save & Close".  
   - Cover the Blocked Restaurants panel, bulk blocking of visible results, import/export of blocked list, etc.

8. **Exporting Data**  
   - Explain the CSV export functionality in detail: what columns are included (core restaurant data + all tracked detail fields + links).  
   - Mention that the export merges live status data and IndexedDB details into a rich, ready-to-use spreadsheet.

9. **Blocking Restaurants**  
   - Describe the full blocking workflow: individual blocking via Ctrl-click, bulk blocking of current filtered results, the dedicated Blocked panel, TXT import/export, and how blocked entries are permanently hidden from the main table while still preserved in the data.

10. **Reset All Data**  
    - Clearly explain what the "Reset All Data" button does (clears localStorage and IndexedDB for this app only) and the confirmation flow.

11. **Map Icon & Google Maps Integration**  
    - Explain exactly what happens when a user clicks the map icon on any row: it opens Google Maps with driving directions from the user's current device location to the restaurant address using the official Google Maps Directions API (client-side URL scheme).

12. **Advanced Usage & Customization Tips** (optional but recommended)  
    - Any additional power-user features, keyboard shortcuts (Cmd/Ctrl+K for search), drag-to-resize table, etc.

**STYLE & TONE GUIDELINES**  
- Write in a friendly, professional, encouraging tone.  
- Use second person ("you") when giving instructions.  
- Prioritize clarity over brevity — be verbose where explanation adds value (especially for technical mechanisms and user workflows).  
- Use proper code formatting for any JavaScript snippets or CSS references.  
- Include helpful tips, warnings, and "pro tips" callouts where appropriate.  
- Ensure the README is immediately useful — someone opening the file should understand the entire app within minutes.

**OUTPUT REQUIREMENTS**  
Output ONLY the complete, ready-to-use content of the new README.md file. Do not include any explanations, meta-commentary, or wrappers outside the Markdown content itself. Start directly with the Markdown.

Begin writing now.