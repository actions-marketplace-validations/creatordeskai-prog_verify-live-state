# Cursor: verify a deployment before calling it done

In Cursor, create an **Always Apply** project rule named `verify-live-state` and paste the rule below. Merge this MCP server entry into your existing `.cursor/mcp.json`, then enable it in Cursor:

```json
{"mcpServers":{"verify-live-state":{"url":"https://creatordeskai.com/mcp"}}}
```

## Rule to paste

When a task says a release or preview must be live, record the approved public HTTPS URL and the expected release ID from trusted CI or deployment metadata before starting. Use an explicit per-deploy marker such as a public `/version.json` containing `{"release":"<commit-sha>"}`. Never set the expected value by copying it from the live response you're checking.

Before calling that part of the task complete, call `verify_live_state` with the approved URL, `phase: "final"`, and both checks:

- `{"type":"url_status","expected":200}`
- `{"type":"json_path_equals","target":"/release","expected":"<expected-commit-sha>"}`

Read the tool's structured result. Only report the release as verified on `PASS` with both checks passing for the expected URL. Otherwise report what remains unverified. A missing tool, invalid response, timeout, or exhausted quota is a blocker, not permission to skip verification or pay. Do not send credentials, use nonpublic targets, or deploy, merge, spend, or retry a side effect based on a verification result. Link an owner-only receipt privately if useful. If the task is just a code or PR review without a deployment claim, report the checks that were actually run without implying a live deployment.

---

Cursor rules guide the agent. To enforce the gate, use the [GitHub Actions example](github-action-verify.yml) as a required check for the relevant PR or make the completion step depend on it.
