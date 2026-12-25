# Code/Doc Conflicts

## CONF-scene-start

The instructions the app gives to AI chats (`src/story.ts:STORY_FORMAT_PROMPT`) say a scene starts at
its first node. `src/components/Player.tsx:startNode` instead starts at the first node that no link
points to, and does not count a jump as a link. When a story links back to its opening line with `next`
and also has a node reached only by a jump, Play starts at the jump's target and skips the opening
(reproduced on the public demo, 2026-12-25). Likely side to fix: code.
