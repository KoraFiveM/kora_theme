---
title: Testing
sidebar_position: 14
---

# Testing

`.workspace/test/run.sh` runs, in order: the Lua tests `.workspace/test/theme.lua`, `.workspace/test/client.lua`, `.workspace/test/bridge.lua` and `.workspace/test/config.lua` (`LUA` can name the interpreter), the Node scripts `.workspace/test/theme-js.cjs` and `.workspace/test/vite-plugin.mjs`, and `.workspace/test/consumers.sh`. `.workspace/test/json.lua` is a JSON helper for the Lua tests.

`.workspace/test/consumers.sh` is a workspace check, not a unit test. It expects the Kora development workspace layout (a `server.cfg` and `resources/[test]/...` several levels above the resource) and verifies that `kora_theme` is ensured first, consumers declare the dependency, bridge users import the bridge, and `theme.css` keeps transparent bodies. It fails outside that layout.

`.workspace/qa/legacy-game.feature` holds manual in-game scenarios for the `kora_qa` panel (registered with `qa_feature` in the manifest): start-up without warnings, the picker, `/theme` colours, fonts and the `/config` editor.
