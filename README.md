# AI Math Grader

A Next.js web app that grades handwritten mathematics exam solutions with vision-capable LLMs. Upload photos (including iPhone HEIC) or PDFs of a student's answers, choose the exam year, and get per-question scores and feedback in Swedish, with a PDF report for offline study.

It was built to help a student prepare for the Hvitfeldtska Spetsutbildning mathematics entrance test in Gothenburg, using past tests from 2010 to 2025, and as hands-on practice with OpenAI, LangChain and the Vercel AI SDK.

Live: https://math.bluehawana.com

## Features

- **Photo upload**: HEIC/HEIF from iPhone converted and optimised server-side with Sharp
- **Vision grading**: the model reads Swedish handwriting and mathematical notation directly from images
- **Multi-page context**: up to 10 pages graded together
- **Provider switching**: OpenAI (default), Anthropic, Google Gemini or Groq, chosen with `LLM_PROVIDER`
- **Two grading paths**: a streaming path (Vercel AI SDK) for live feedback and a structured path (LangChain LCEL with a Zod schema and rubric) for validated JSON results
- **Answer key** for the 2010–2025 tests (`public/answer-key.json`)
- **PDF report** generated in the browser with jsPDF

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Vercel AI SDK, LangChain, Zod, Sharp, heic-convert, jsPDF, poppler `pdftotext`.

## How it works

```mermaid
graph TD
    A[Upload: HEIC / JPEG / PDF] --> B{File type}
    B -->|Image| C[Sharp: convert and optimise]
    B -->|PDF| D[pdftotext: extract text]
    C --> E[Vision grading, multi-page]
    D --> F[Text grading]
    E --> G[LLM provider]
    F --> G
    G --> H[Structured results]
    H --> I[Results UI and PDF report]
```

API routes in `ai-math-grader-openai/src/app/api/`:

| Route | Purpose |
|---|---|
| `grade-image` | Vision grading of photos |
| `grade` | Text-based grading from extracted PDF text |
| `grade-langchain` | Structured grading with LangChain |
| `exams` | Lists exam years and extracts their text |

More detail in [ARCHITECTURE.md](ARCHITECTURE.md).

## Getting started

Prerequisites: Node.js 18+, `poppler-utils` (for `pdftotext`), and an API key for one provider.

```bash
git clone https://github.com/bluehawana/AI-Math-Grader-OpenAI.git
cd AI-Math-Grader-OpenAI/ai-math-grader-openai

npm install
cp env.example .env       # set LLM_PROVIDER and that provider's key
npm run dev
```

Environment variables (see `env.example`): `LLM_PROVIDER` (`openai`, `anthropic`, `google` or `groq`), and for the chosen provider `OPENAI_API_KEY` / `OPENAI_MODEL`, `ANTHROPIC_API_KEY` / `ANTHROPIC_MODEL`, `GOOGLE_GENERATIVE_AI_API_KEY` / `GOOGLE_MODEL`, or `GROQ_API_KEY` / `GROQ_MODEL`.

Deployment to a Linux VPS with Next.js standalone output, PM2 and Nginx is described in [ai-math-grader-openai/DEPLOY_VPS.md](ai-math-grader-openai/DEPLOY_VPS.md).

## Repository structure

- `ai-math-grader-openai/`: the Next.js app
  - `src/app/api/`: grading API routes
  - `src/lib/providers.ts`: provider adapter
  - `src/lib/langchain/`: LCEL grader, rubric and schema
  - `src/components/`: upload, streaming output, results and PDF report
- `exams/`: entrance test PDFs used as reference
- `handbok/`: a study handbook for the test (Markdown, HTML, LaTeX, PDF)

## License

MIT License.
