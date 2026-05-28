# PR Review Bot — Execution Plan

> **For AI agents / Claude Code**: This is a structured execution plan.
> Read this file top-to-bottom before taking any action.
> Follow phases in order. Complete all tasks in a phase before moving to the next.
> Check off tasks as you complete them by replacing `[ ]` with `[x]`.

---

## Project Context

**What we're building**: A GitHub bot that automatically reviews pull requests using Claude AI.
It posts inline comments on specific lines of code AND a summary comment at the end of the PR.

**Target codebase languages**: Java and JavaScript/TypeScript

**How it runs**: As a GitHub Actions workflow triggered on `pull_request` events.

**Key constraint**: Must work within GitHub Actions environment — no persistent server, no database.

---

## Repository Structure to Create

```
pr-review-bot/
├── .github/
│   └── workflows/
│       └── pr-review.yml        # GitHub Actions trigger
├── src/
│   ├── index.ts                 # Entry point
│   ├── github/
│   │   └── client.ts            # Octokit wrapper
│   ├── ai/
│   │   ├── reviewer.ts          # Claude API integration
│   │   └── prompts/
│   │       ├── java.ts          # Java-specific review prompt
│   │       └── javascript.ts    # JS/TS-specific review prompt
│   ├── parser/
│   │   └── diffParser.ts        # Parse raw GitHub diff
│   └── types/
│       └── index.ts             # Shared TypeScript types
├── tests/
│   ├── diffParser.test.ts
│   └── reviewer.test.ts
├── .pr-review.yml               # Per-repo config
├── package.json
├── tsconfig.json
└── README.md
```

---

## Phase 1 — Project Setup

**Goal**: Initialize project, install dependencies, configure TypeScript.

### Tasks

- [ ] **1.1** Create project directory and initialize npm:
  ```bash
  mkdir pr-review-bot && cd pr-review-bot
  npm init -y
  ```

- [ ] **1.2** Install production dependencies:
  ```bash
  npm install @anthropic-ai/sdk @octokit/rest @octokit/webhooks zod js-yaml
  ```

- [ ] **1.3** Install dev dependencies:
  ```bash
  npm install -D typescript @types/node @types/js-yaml tsx vitest eslint prettier
  ```

- [ ] **1.4** Create `tsconfig.json` with the following config:
  ```json
  {
    "compilerOptions": {
      "target": "ES2022",
      "module": "commonjs",
      "lib": ["ES2022"],
      "outDir": "./dist",
      "rootDir": "./src",
      "strict": true,
      "esModuleInterop": true,
      "skipLibCheck": true,
      "forceConsistentCasingInFileNames": true,
      "resolveJsonModule": true
    },
    "include": ["src/**/*"],
    "exclude": ["node_modules", "dist"]
  }
  ```

- [ ] **1.5** Add scripts to `package.json`:
  ```json
  {
    "scripts": {
      "build": "tsc",
      "start": "node dist/index.js",
      "dev": "tsx src/index.ts",
      "test": "vitest run",
      "test:watch": "vitest"
    }
  }
  ```

- [ ] **1.6** Create all directories:
  ```bash
  mkdir -p .github/workflows src/github src/ai/prompts src/parser src/types tests
  ```

**Phase 1 done when**: `npm run build` succeeds with no errors on an empty `src/index.ts`.

---

## Phase 2 — TypeScript Types

**Goal**: Define all shared types before writing logic. This prevents type errors in later phases.

### Tasks

- [ ] **2.1** Create `src/types/index.ts` with these interfaces:

  ```typescript
  export interface PRFile {
    filename: string;
    status: 'added' | 'modified' | 'removed' | 'renamed';
    patch?: string;          // raw diff patch
    language: 'java' | 'javascript' | 'typescript' | 'other';
  }

  export interface InlineComment {
    path: string;            // file path relative to repo root
    line: number;            // line number in the NEW file
    body: string;            // markdown comment text
    severity: 'error' | 'warning' | 'suggestion';
  }

  export interface ReviewSummary {
    score: number;           // 0–100
    verdict: 'approve' | 'request_changes' | 'comment';
    strengths: string[];
    issues: string[];
    body: string;            // full markdown summary for PR comment
  }

  export interface ReviewResult {
    inline_comments: InlineComment[];
    summary: ReviewSummary;
  }

  export interface ReviewConfig {
    max_files: number;
    max_tokens_per_request: number;
    languages: string[];
    ignore_patterns: string[];
    block_merge_below_score: number | null;
  }
  ```

**Phase 2 done when**: All types compile without errors.

---

## Phase 3 — Diff Parser

**Goal**: Parse the raw patch format from GitHub API into structured, usable objects.

### Context for AI

GitHub API returns each changed file with a `patch` field that looks like:
```
@@ -10,6 +10,8 @@ public class UserService {
-    private String name;
+    private String userName;
+    private String email;
     public UserService() {
```
Lines starting with `+` are additions, `-` are deletions, ` ` (space) are context.
The `@@` header tells us the starting line number in the new file.

### Tasks

- [ ] **3.1** Create `src/parser/diffParser.ts` that exports:
    - `parsePatch(patch: string): { line: number; content: string; type: 'add' | 'del' | 'ctx' }[]`
        - Parses a single file's patch into line-by-line objects with correct line numbers
    - `detectLanguage(filename: string): PRFile['language']`
        - Returns `'java'` for `.java`, `'javascript'` for `.js`, `'typescript'` for `.ts`, `'other'` for everything else
    - `filterReviewableFiles(files: any[], config: ReviewConfig): PRFile[]`
        - Filters out files matching `ignore_patterns` (glob match)
        - Filters to only files matching configured `languages`
        - Limits to `config.max_files` files, prioritizing modified > added > renamed

- [ ] **3.2** Create `tests/diffParser.test.ts` with tests for:
    - `parsePatch` correctly extracts line numbers from `@@` headers
    - `detectLanguage` returns correct language for each extension
    - `filterReviewableFiles` respects max_files limit and ignore patterns

- [ ] **3.3** Run tests:
  ```bash
  npm test
  ```

**Phase 3 done when**: All diffParser tests pass.

---

## Phase 4 — Claude AI Reviewer

**Goal**: Build the core AI review logic that calls Claude and returns structured results.

### Context for AI

Claude must return a **strict JSON object** — not markdown, not prose.
Use `zod` to validate the response shape before using it.
If Claude returns invalid JSON, retry once, then skip and return an empty review.

### Tasks

- [ ] **4.1** Create `src/ai/prompts/java.ts` that exports a `JAVA_SYSTEM_PROMPT` string.
  The prompt must instruct Claude to:
    - Review for: null pointer risks, resource leaks, improper exception handling, naming conventions (camelCase methods, PascalCase classes), raw type usage, missing `@Override`
    - Output ONLY valid JSON matching the `ReviewResult` type — no preamble, no markdown fences
    - For each inline comment, include the exact file path and line number from the diff
    - Score rubric: 90–100 = excellent, 70–89 = good with minor issues, 50–69 = needs work, below 50 = significant problems

- [ ] **4.2** Create `src/ai/prompts/javascript.ts` that exports a `JS_SYSTEM_PROMPT` string.
  Same structure as Java prompt but review for:
    - `var` usage instead of `const`/`let`, missing error handling in async functions, `==` instead of `===`, console.log left in production code, unused variables, missing TypeScript types if `.ts` file

- [ ] **4.3** Create `src/ai/reviewer.ts` that exports:

  ```typescript
  // Main function — takes parsed files, returns review
  export async function reviewPR(
    files: PRFile[],
    config: ReviewConfig
  ): Promise<ReviewResult>
  ```

  Implementation requirements:
    - Group files by language (java vs js/ts)
    - For each group, build a prompt with: system prompt (language-specific) + user message containing the diffs
    - Call `claude-sonnet-4-20250514` with `max_tokens: 4096`
    - Parse and validate response with zod
    - Merge results from multiple language groups into one `ReviewResult`
    - Handle API errors gracefully: log error, return empty review (don't crash the action)

- [ ] **4.4** Create `tests/reviewer.test.ts` with mocked Anthropic client tests for:
    - Valid JSON response is parsed correctly
    - Invalid JSON triggers retry
    - API error returns empty review without throwing

- [ ] **4.5** Run tests:
  ```bash
  npm test
  ```

**Phase 4 done when**: All reviewer tests pass, no TypeScript errors.

---

## Phase 5 — GitHub Client

**Goal**: Wrap all GitHub API calls in one clean module.

### Tasks

- [ ] **5.1** Create `src/github/client.ts` that exports these functions:

  ```typescript
  // Initialize Octokit with token from env
  export function createGitHubClient(token: string): Octokit

  // Get all changed files for a PR with their diffs
  export async function getPRFiles(
    client: Octokit,
    owner: string,
    repo: string,
    pullNumber: number
  ): Promise<PRFile[]>

  // Post review with inline comments + summary in one API call
  export async function postReview(
    client: Octokit,
    owner: string,
    repo: string,
    pullNumber: number,
    commitId: string,
    result: ReviewResult
  ): Promise<void>

  // Add a label to the PR (e.g. "ai-reviewed", "needs-work")
  export async function addLabel(
    client: Octokit,
    owner: string,
    repo: string,
    pullNumber: number,
    label: string
  ): Promise<void>
  ```

- [ ] **5.2** In `postReview`, map `InlineComment[]` to GitHub's review comment format:
  ```typescript
  // GitHub API expects this shape for inline comments:
  {
    path: string,       // file path
    line: number,       // line in new file
    body: string        // comment text — prepend severity emoji:
                        // error → ❌, warning → ⚠️, suggestion → 💡
  }
  ```

- [ ] **5.3** In `postReview`, set `event` based on `summary.verdict`:
    - `'approve'` → `'APPROVE'`
    - `'request_changes'` → `'REQUEST_CHANGES'`
    - `'comment'` → `'COMMENT'`

**Phase 5 done when**: TypeScript compiles with no errors. Manual test with a real PR optional.

---

## Phase 6 — Entry Point & Config

**Goal**: Wire everything together in `src/index.ts` and add per-repo config support.

### Tasks

- [ ] **6.1** Create `.pr-review.yml` (default config template):
  ```yaml
  max_files: 20
  max_tokens_per_request: 8000
  languages:
    - .java
    - .js
    - .ts
  ignore_patterns:
    - "**/*.test.ts"
    - "**/*.spec.js"
    - "**/node_modules/**"
    - "**/dist/**"
    - "**/__generated__/**"
  block_merge_below_score: null   # set to e.g. 60 to block low-quality PRs
  ```

- [ ] **6.2** Create `src/index.ts` as the main entry point:
    - Read env vars: `GITHUB_TOKEN`, `ANTHROPIC_API_KEY`, `GITHUB_REPOSITORY`, `PR_NUMBER`, `PR_HEAD_SHA`
    - Validate all required env vars are present — exit with code 1 and clear error message if missing
    - Load `.pr-review.yml` config (fall back to defaults if file not found)
    - Call `getPRFiles` → `reviewPR` → `postReview` in sequence
    - If `config.block_merge_below_score` is set and `summary.score` is below it, exit with code 1 (this causes the GitHub Action to fail and block merge)
    - Log progress to stdout at each step (GitHub Actions shows this in workflow logs)

- [ ] **6.3** Create `.github/workflows/pr-review.yml`:
  ```yaml
  name: AI PR Review

  on:
    pull_request:
      types: [opened, synchronize, reopened]

  jobs:
    review:
      runs-on: ubuntu-latest
      permissions:
        pull-requests: write
        contents: read

      steps:
        - uses: actions/checkout@v4

        - uses: actions/setup-node@v4
          with:
            node-version: '20'
            cache: 'npm'

        - run: npm ci

        - run: npm run build

        - run: node dist/index.js
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
            ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
            GITHUB_REPOSITORY: ${{ github.repository }}
            PR_NUMBER: ${{ github.event.pull_request.number }}
            PR_HEAD_SHA: ${{ github.event.pull_request.head.sha }}
  ```

**Phase 6 done when**: `npm run build` succeeds and `dist/index.js` exists.

---

## Phase 7 — End-to-End Test

**Goal**: Verify the bot works on a real PR before declaring done.

### Tasks

- [ ] **7.1** Add `ANTHROPIC_API_KEY` to GitHub repository secrets.

- [ ] **7.2** Create a test branch with intentional code issues:
  ```bash
  git checkout -b test/pr-review-bot
  ```
  Add a Java file with: raw types, missing null check, wrong naming.
  Add a JS file with: `var`, `==`, leftover `console.log`.

- [ ] **7.3** Open a PR from `test/pr-review-bot` → `main`.

- [ ] **7.4** Verify in the PR:
    - GitHub Actions workflow runs without error
    - Inline comments appear on the correct lines
    - Summary comment appears at the bottom of the PR
    - Score is displayed in the summary

- [ ] **7.5** Check GitHub Actions logs for any warnings or errors to fix.

**Phase 7 done when**: Bot successfully reviews a real PR with both inline comments and summary.

---

## Definition of Done

All phases complete when:

- [ ] All unit tests pass (`npm test`)
- [ ] TypeScript compiles with zero errors (`npm run build`)
- [ ] Bot successfully reviews a real PR on GitHub
- [ ] Inline comments appear on correct lines for both Java and JS files
- [ ] PR summary includes score, verdict, strengths, and issues
- [ ] GitHub Actions workflow completes in under 2 minutes
- [ ] README.md documents setup steps and env vars required

---

## Known Constraints & Gotchas

> Read these before starting implementation to avoid common mistakes.

- **GitHub diff line numbers**: The `line` field in `InlineComment` must refer to the line in the **new** file (after changes), not the original. Parse `@@` headers carefully.
- **GitHub Review API limit**: Maximum 32 inline comments per review request. If Claude returns more, truncate to the top 32 by severity (errors first).
- **Token limits**: Large PRs can exceed Claude's context window. Chunk by file, not by line. Never split a single file across two API calls.
- **GitHub Actions permissions**: The workflow needs `pull-requests: write` explicitly — it is NOT included in the default `GITHUB_TOKEN` permissions.
- **Rate limiting**: GitHub API allows 5000 requests/hour with a user token. For large repos with many PRs, add 1s delay between API calls.
- **`js-yaml` types**: Import as `import yaml from 'js-yaml'` with `esModuleInterop: true` in tsconfig.

---

## Quick Reference

| Command | Purpose |
|---|---|
| `npm run dev` | Run locally for testing |
| `npm run build` | Compile TypeScript |
| `npm test` | Run all unit tests |
| `node dist/index.js` | Run compiled bot (needs env vars) |

| Env var | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | From console.anthropic.com |
| `GITHUB_TOKEN` | Yes | Auto-injected by GitHub Actions |
| `GITHUB_REPOSITORY` | Yes | Format: `owner/repo` |
| `PR_NUMBER` | Yes | Pull request number |
| `PR_HEAD_SHA` | Yes | Head commit SHA of the PR |
