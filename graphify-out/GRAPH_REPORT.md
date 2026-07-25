# Graph Report - .  (2026-07-26)

## Corpus Check
- Large corpus: 1258 files · ~2,405,628 words. Semantic extraction will be expensive (many Claude tokens). Consider running on a subfolder.

## Summary
- 6953 nodes · 17529 edges · 1 communities
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 156 edges (avg confidence: 0.75)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Codebuff Freebuff Repository

## God Nodes (most connected - your core abstractions)
1. `useTheme()` - 154 edges
2. `Logger` - 98 edges
3. `useChatStore` - 71 edges
4. `error()` - 66 edges
5. `getCliEnv()` - 59 edges
6. `CodebuffClient` - 58 edges
7. `ContentBlock` - 53 edges
8. `CodebuffToolOutput` - 52 edges
9. `Chat()` - 51 edges
10. `logger` - 50 edges

## Surprising Connections (you probably didn't know these)
- `pipelineFn()` --indirect_call--> `chunk()`  [INFERRED]
  cli/src/__tests__/release/proxy-http-get.test.ts → packages/llm-providers/src/openai-compatible/chat/openai-compatible-chat-language-model.test.ts
- `handleStepsDefault()` --indirect_call--> `extractErrorMessage()`  [INFERRED]
  agents/file-explorer/file-picker.ts → cli/src/utils/error-handling.ts
- `handleStepsMax()` --indirect_call--> `extractErrorMessage()`  [INFERRED]
  agents/file-explorer/file-picker.ts → cli/src/utils/error-handling.ts
- `parseTestArgs()` --references--> `Command`  [EXTRACTED]
  cli/src/__tests__/cli-args.test.ts → scripts/tmux/tmux-viewer/types.ts
- `ValidationErrorPopoverProps` --references--> `FeedbackCategory`  [EXTRACTED]
  cli/src/components/validation-error-popover.tsx → common/src/constants/feedback.ts

## Import Cycles
- 3-file cycle: `cli/src/project-files.ts -> cli/src/utils/auth.ts -> cli/src/utils/logger.ts -> cli/src/project-files.ts`
- 4-file cycle: `packages/agent-runtime/src/run-agent-step.ts -> packages/agent-runtime/src/run-programmatic-step.ts -> packages/agent-runtime/src/tools/tool-executor.ts -> packages/agent-runtime/src/tools/handlers/tool/spawn-agent-utils.ts -> packages/agent-runtime/src/run-agent-step.ts`
- 4-file cycle: `packages/agent-runtime/src/run-agent-step.ts -> packages/agent-runtime/src/tools/stream-parser.ts -> packages/agent-runtime/src/tools/tool-executor.ts -> packages/agent-runtime/src/tools/handlers/tool/spawn-agent-utils.ts -> packages/agent-runtime/src/run-agent-step.ts`

## Communities (1 total, 0 thin omitted)

### Community 0 - "Codebuff Freebuff Repository"
Cohesion: 0.00
Nodes (5240): createMockAgentState(), mockLogger, firstPrunerSpawn(), budgetFor(), definition, definition, buildDeepSystemPrompt(), buildDeepInstructionsPrompt() (+5232 more)

## Knowledge Gaps
- **2077 isolated node(s):** `mockLogger`, `definition`, `definition`, `definition`, `definition` (+2072 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Are the 63 inferred relationships involving `error()` (e.g. with `getAllTsFiles()` and `loadAgentDefinition()`) actually correct?**
  _`error()` has 63 INFERRED edges - model-reasoned connections that need verification._
- **What connects `mockLogger`, `definition`, `definition` to the rest of the system?**
  _2077 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Codebuff Freebuff Repository` be split into smaller, more focused modules?**
  _Cohesion score 0.0007252790683856776 - nodes in this community are weakly interconnected._