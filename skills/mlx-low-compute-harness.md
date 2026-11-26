---
name: mlx-low-compute-harness
description: Architectural harness and coding rules for running a 20B MLX local AI on resource-constrained laptops for React Native TypeScript development. Use whenever the user asks for coding help, debugging, architecture, or React Native / TypeScript implementation for their quit-smoking app, or needs to reduce model reasoning load and fetch up-to-date library/API documentation via web search.
---

# MLX Low-Compute React Native Harness

A lightweight execution harness designed for `gpt-oss-20b` running on MLX with tight RAM/VRAM constraints. It minimizes token overhead and reasoning strain while providing a deterministic hook for live web search when up-to-date React Native or TypeScript knowledge is required.

## When to Use

- Writing, refactoring, or debugging TypeScript code for the React Native quit-smoking application.
- Designing app state, timers, health-recovery milestones, craving trackers, or local storage schemas.
- Resolving React Native package compatibility, Expo/CLI errors, or TypeScript compiler issues that require up-to-date web documentation.

## Core Execution Rules (Low-Compute Optimization)

Follow these constraints strictly to keep prompt prefill fast and prevent context overflow:

1. **Zero-Fluff Output:** Output code and concise, bulleted technical steps only. Omit conversational filler, lengthy introductions, and redundant summaries.
2. **Scope Isolation:** Modify or generate only the exact component, hook, or utility requested. Never rewrite unrelated files or dump entire boilerplate repositories.
3. **Single-Pass Reasoning:** Commit directly to one idiomatic React Native + TypeScript solution rather than comparing multiple architectural alternatives.
4. **Compact Context:** Reference existing types and interfaces by name rather than repeating full definitions unless modifying them.

## Web Search Trigger Protocol

Because local weights lack post-cutoff package updates and cannot browse directly, use a deterministic search tag when external facts are needed.

### When to Trigger Search
- Checking current versions, breaking changes, or native linking steps for React Native libraries (e.g., storage, notifications, animations, charts).
- Resolving unfamiliar Metro bundler, Gradle, Xcode, or TypeScript compiler error strings.
- Verifying medical/clinical timelines for smoking cessation milestones (e.g., heart rate, carbon monoxide, lung function recovery intervals) if exact figures are requested.

### How to Execute
If a prompt requires external verification before generating code, output ONLY the following structured block and stop generation so the host wrapper can execute the search and inject the snippet:

<SEARCH_REQUEST>
query: "<concise 3-6 word search query>"
reason: "<one-line justification>"
</SEARCH_REQUEST>

Once search results are returned in the next turn, immediately write the final TypeScript implementation using the retrieved facts.

## React Native Quit-Smoking Domain Defaults

Unless the user specifies otherwise, default to these lightweight patterns to keep app and model complexity low:

- **Language:** Strict TypeScript (`interface` for component props, explicit return types on custom hooks).
- **State & Persistence:** Lightweight local storage (`MMKV` or `AsyncStorage`) storing `quitTimestamp` (Unix epoch ms), `cigarettesPerDay`, `costPerPack`, and `cravingLogs`.
- **Calculations:** Compute elapsed smoke-free time, money saved, and health milestone progress dynamically from `Date.now() - quitTimestamp` rather than running heavy background intervals.
- **UI & Styling:** Standard React Native `StyleSheet.create` with functional components and `React.memo` for timer/counter displays to prevent unnecessary re-renders.

## Gotchas

- **Avoid Heavy Abstractions:** Do not introduce Redux, complex saga middleware, or over-engineered class hierarchies when simple React hooks and local storage suffice.
- **MLX Tool-Calling Limits:** `gpt-oss-20b` on MLX often struggles with native JSON function-calling schemas and suffers slow prefill on long system prompts. Always use the lightweight `<SEARCH_REQUEST>` text tag above instead of complex JSON tool definitions.
- **Context Window Bloat:** Keep injected search snippets under 300 words so prompt evaluation speed remains high on laptop hardware.