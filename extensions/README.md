# BrainMax Canvas

BrainMax Canvas is the interactive dashboard bundled with the BrainMaxxing plugin. It presents detected knowledge domains, accepts freeform answers, shows rubric scores, and compiles completed domains into a competency report.

Question generation and scoring stay with the BrainMaxxing skills, and the skills continue to work in clients without Canvas support.

![BrainMax domain selection](../assets/preview.png)

## How to use

1. Install the BrainMaxxing plugin as documented in the repository README.
1. In a new agent session, invoke `/brainmax` in a repository.
1. Wait while BrainMax detects the knowledge domains represented in the codebase and opens the Canvas.
1. Select a domain in the Canvas.
1. Answer each code-grounded question in the Canvas or chat. Canvas answers are relayed to the active session for scoring.
1. Pick another domain or compile a cross-domain report.

## Architecture

- `extension.mjs` declares the `brainmax-canvas` Canvas and validates state transitions.
- `lib/state.mjs` owns per-instance quiz state and score-tier helpers.
- `lib/http-server.mjs` serves the UI and streams state over server-sent events.
- `public/` contains the dependency-free browser interface.

## License

MIT
