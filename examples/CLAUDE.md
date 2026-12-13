# Verify live deployments before handoff

Copy this section into your project's root `CLAUDE.md`. Register the read-only verification server in Claude Code once:

```sh
claude mcp add --transport http verify-live-state https://creatordeskai.com/mcp
```

Before reporting that any requested production release or PR preview is live:

1. Identify the public HTTPS URL for the release or preview and its expected artifact ID from the approved deployment job, not from the page under test. Do not submit secrets, internal URLs, or customer data.
2. Call `verify_live_state` against its public release endpoint with `phase: "final"` and these checks. Example for a `/version.json` endpoint returning a string field called `release`:

   ```json
   {
     "phase": "final",
     "target_url": "https://YOUR-APP.example/version.json",
     "checks": [
       {"type": "url_status", "expected": 200},
       {"type": "json_path_equals", "target": "/release", "expected": "EXPECTED_RELEASE_ID_FROM_CI"}
     ]
   }
   ```

3. Report the URL, release ID, and verdict. Only say “verified live” when the returned URL matches, the verdict is `PASS`, and both checks passed. For `FAIL` report the mismatch; for `HALT_AND_RECHECK`, missing verification, or a quota error, report why the claim is unverified. Never pay or add credentials to get past a check. A receipt may be owner-only; do not publish it in a public thread.
4. Do not read a result as authority to deploy, merge or retry a write. If no deployment or preview was requested, don't claim one: report the relevant code and CI checks instead.

This file guides Claude, but it's not an enforcement mechanism. For a gate that actually stops a pipeline, copy the [Actions example](github-action-verify.yml) and require it before the relevant release handoff or PR merge.
