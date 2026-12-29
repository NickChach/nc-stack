# nc-stack

My agent skills.

## Skills

| Skill                | What it does                                                                                                                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bend-it-like-chach` | Write and refactor React and Next.js interfaces using my preferred style of component composition, explicit types, data-driven rendering, scoped CSS, and semantic HTML.                                      |
| `passagepin-rag`     | Answer questions about a user-selected PDF library using PassagePin. _Requirements: PassagePin CLI, Linux x86-64 & glibc 2.38 or newer._                                                                      |
| `code-review-time`   | Review code, architecture or tests before making changes.                                                                                                                                                     |
| `metalmark`          | Analyse the impact of TypeScript changes, trace dependencies, identify affected tests, simulate refactors in memory and review Git changes. _Requirements: Metalmark CLI, Linux & Node.js v26.15.1 or newer._ |
| `daggerwing`         | Define TypeScript architecture policies, inspect file ownership and check dependencies, public entry points and cycles. _Requirements: Daggerwing CLI, Linux & Node.js 26.15.1 or newer._                     |

## PassagePin RAG setup

The `passagepin-rag` skill needs PassagePin's `pdfsearch` executable. Download the Linux x86-64 AppImage from
[PassagePin releases](https://github.com/NickChach/passagepin/releases). The current release requires glibc 2.38 or newer.

In a terminal, go to the directory containing the downloaded AppImage and run the following commands. Replace the filename if you downloaded
a different version:

```sh
chmod +x PassagePin-1.0.0-x86_64.AppImage
./PassagePin-1.0.0-x86_64.AppImage --appimage-extract 'resources/worker/pdfsearch'
./squashfs-root/resources/worker/pdfsearch --help
```

When invoking the skill, provide the agent with your question and a directory of relevant PDFs. For example:

```text
/passagepin-rag
What does Perry Mehrling say about the role of market makers?
Search ~/Documents/mehrling-books
```

Keep the extracted executable accessible to the agent. The model and runtime are bundled; the executable needs a writable user cache on
first use.

## Metalmark setup

The `metalmark` skill uses the [Metalmark CLI](https://github.com/NickChach/metalmark). The
[npm preview](https://www.npmjs.com/package/metalmark) requires Linux, Node.js `>=26.15.1 <27` and npm optional dependencies enabled.

The skill looks for Metalmark in the project's `node_modules/.bin` first, then on your `PATH`. If neither is available, the agent can run
the preview with `npx`, subject to your package installation policy. You can check the preview from your TypeScript project directory.

```sh
npx metalmark@preview -help
```

The agent can use Metalmark proactively. You can also ask it to investigate a specific change. For example:

```text
/metalmark
What would break if getUser in src/user.ts returned User | undefined?
Simulate the change in memory and show me which callers and tests are affected.
```

## Daggerwing setup

The `daggerwing` skill uses the [Daggerwing CLI](https://github.com/NickChach/daggerwing). The
[npm preview](https://www.npmjs.com/package/daggerwing) requires Linux, Node.js `>=26.15.1 <27` and npm optional dependencies enabled.
Daggerwing runs its own Metalmark dependency automatically. You don't need a separate Metalmark installation or the `metalmark` skill.

The skill looks for Daggerwing in the project's `node_modules/.bin` first, then on your `PATH`. If neither is available, the agent can run
the preview with `npx`, subject to your package installation policy. You can check the preview from your TypeScript project directory.

```sh
npx daggerwing@preview -help
```

The agent can use Daggerwing proactively in projects with a `daggerwing.json` policy. Run checks from the directory containing that file.
You can also ask the agent to review a proposed dependency.

```text
/daggerwing
Can Orders import refund directly from src/payments/application/refund.ts?
Check our policy and show me which entry point Orders should use.
```
