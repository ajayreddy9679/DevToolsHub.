# DevToolsHub

A React + Vite starter for a free developer and student tools website.

## Run locally

1. Install Node.js (LTS).
2. Extract this ZIP and open the `DevToolsHub` folder in VS Code.
3. Open the VS Code terminal and run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (usually http://localhost:5173).

## Included tools

- Smart JSON Visualizer: formatter, validator, expandable tree and JSON comparison
- Live Code Playground: HTML/CSS/JavaScript editor with sandboxed preview
- SQL Query Visualizer: SQL formatter and explanations of common clauses
- Case Converter, Base64, URL Encoder/Decoder, QR Generator
- Password Generator, UUID Generator, Regex Tester
- Percentage, CGPA estimate and Word Counter

## Notes before publishing

- QR generation currently calls a third-party QR service. Do not submit sensitive data.
- CGPA conversion is approximate (CGPA × 9.5); replace it with your institution's official formula.
- SQL explanations are educational clause detection, not a SQL parser or database execution engine.
- Add real About, Contact, Privacy Policy and Terms pages, plus sitemap/robots and SEO metadata before applying for advertising.
- Test every tool, accessibility, mobile layout and security before deployment.
