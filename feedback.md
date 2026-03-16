# Feedback for the IBM Bob Team

During the development of the Universal Spec Architect MCP server, we gathered the following feedback regarding IBM Bob's capabilities and developer experience:

## What Worked Well
1. **Steering Files (`.bob/steering/`)**: The ability to provide persistent context (Product, Tech, Structure) is incredibly powerful. It prevents the assistant from "forgetting" the project architecture over long sessions.
2. **Custom Modes (`.bob/modes/`)**: Defining a custom "Spec Architect" mode allowed us to completely change Bob's default behavior (from "eager coder" to "methodical planner") without needing to paste a massive prompt every time.
3. **MCP Integration**: The integration with the Model Context Protocol is solid. Bob successfully discovered and utilized the 6 custom tools we exposed via our Python server.

## Areas for Improvement
1. **Tool Registration Timing**: We encountered a critical bug where tools registered *after* `mcp.run()` were invisible to the assistant. While this was a bug in our server code, Bob's error surfacing could be improved. When Bob tried to call an unregistered tool, the error message was somewhat opaque.
2. **Strict Formatting Adherence**: Even with strong system prompts, Bob occasionally struggled to strictly adhere to the EARS notation (`WHEN... THE SYSTEM SHALL...`) on the first try. We had to build validation logic into the MCP server to reject bad inputs and force Bob to try again. Improved instruction-following for strict syntax would be beneficial.
3. **Relative Paths in MCP Config**: The `.bob/mcp.json` relies on the current working directory being correct when launching the server. If a user opens a sub-folder in VS Code, the server fails to start because `src/universal_spec_mcp/server.py` cannot be found. Better path resolution (e.g., relative to the `.bob` folder itself) would improve reliability.
