# My ePortfolio — editable website starter

A responsive, static ePortfolio built with **HTML, CSS and a small amount of JavaScript**. It does not require a database, framework, build step or paid software.

## Preview it on your computer

1. Extract the ZIP file (if you received the ZIP).
2. Open the `eportfolio-site` folder.
3. Double-click `index.html` to open the website in your browser.

For the best preview, use a current version of Chrome, Firefox, Edge or Safari. The fonts load from Google Fonts when you have an internet connection; the site still works without them.

## Personalise it before submission

Open `index.html` in a text editor such as Visual Studio Code or Notepad. Search for square-bracket prompts such as `[Your name]` and replace them with your own writing.

### Section 1 — Introduction
- Replace the prompts in the purpose paragraph with your own reason for creating the portfolio.
- Complete the Letter to Self with your identity, values, learning journey, milestones, challenges and personal growth.

### Section 2 — Evidence of Learning
- Replace the first three card titles with the exact names of your **three mandatory assignments**.
- For every card, write a short description and a reflection explaining its significance, what you learned and how it contributed to your development.
- The starter has six entries. Keep at least six and no more than twelve entries.
- Add your real files or links. To include a PDF, create a link in the relevant card where the visible text currently says `ADD YOUR ASSIGNMENT FILE OR LINK HERE`. For example:

  ```html
  <a class="artifact-file" href="artifacts/my-assignment.pdf" target="_blank" rel="noopener">
    <span class="file-symbol" aria-hidden="true">↗</span>
    <span>VIEW ASSIGNMENT PDF</span>
  </a>
  ```

  Then place `my-assignment.pdf` inside the `artifacts` folder. Change the file name and link for each artifact. You can also link to a document stored online, provided your instructor can access it.

- To add another artifact, copy one complete `<article class="artifact-card"> ... </article>` block in `index.html`, paste it inside `.artifact-grid`, and update its number, title, description, reflection and file link. Do not exceed 12 entries.

### Section 3 — Future Goals and Reflections
- Replace the prompts with specific personal and professional goals.
- Explain how your programme experiences will guide your next steps and identify areas where you want to continue improving.

Also replace `[YOUR NAME]` in the footer and page title if desired. The hero image is `assets/hero-workspace.png`; replace it with your own image using the same filename if you want to keep the existing layout unchanged.

## Publish it online

This is a static website, so you can publish the complete `eportfolio-site` folder using a static hosting service such as **GitHub Pages** or **Netlify**. Upload the whole folder/repository, not just `index.html`, because the CSS, JavaScript and hero image are stored in their own folders. No server-side code or installation is needed.

## Useful notes

- The **Print portfolio** button opens your browser's print dialog. Choose **Save as PDF** to create a PDF copy.
- The page is responsive and includes a mobile navigation menu.
- No visitor information is collected and there is no backend.
- Before submitting, test every artifact link and check the page on both a desktop and a phone-sized screen.
