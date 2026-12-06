# AI Code Refactor

Paste or upload a source file, pick its language, and an OpenAI model refactors it. The model also explains each change: what it changed, where, and why.

Built with Next.js, React, TypeScript and Tailwind CSS. The response streams in as it is generated.

## What I built

This started as a fork of Mckay Wrigley's [AI Code Translator](https://github.com/mckaywrigley/ai-code-translator), which translates code between languages. I turned it into a refactoring tool:

- **Refactor and explain instead of translate:** rewrote the prompt so the model refactors the code and justifies each refactored section, and removed the output-language step that translation needed.
- **File upload:** added an `UploadButton` component (`components/UploadButton.tsx`) that reads a local source file with the `FileReader` API and loads it into the editor, so you don't have to paste.
- **Upgraded the stack:** Next.js 13 → 16 and TypeScript 5.0 → 5.1.

## Run it locally

Requires Node.js 20+ and an OpenAI API key.

```bash
npm install
cp .env.local.example .env.local   # then put your key in .env.local
npm run dev                        # http://localhost:3000
```

You can also paste a key into the key field on the page. It is stored only in your browser's `localStorage`.

`.env.local` is git-ignored. Never commit a real key.

## Credits

Original project: [mckaywrigley/ai-code-translator](https://github.com/mckaywrigley/ai-code-translator).
