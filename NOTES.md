# Review Notes

Suggested changes from the code/security review.

## Security

- Fix the README authentication example so cron routes reject requests when `CRON_SECRET` is unset. The current snippet can allow unauthenticated requests if both the bearer token and `process.env.CRON_SECRET` are `undefined`.
- Keep the safer validation pattern from `examples/nextjs-api-route.ts`: require an authorization header, require `CRON_SECRET` to be configured, then compare the bearer token.
- Consider whether the runner should warn or fail when neither `cronSecret` nor `process.env.CRON_SECRET` is set. The current behavior silently sends unauthenticated cron requests.
- Upgrade `node-cron` when practical. `npm audit --omit=dev` reports `node-cron@3.0.3` depends on vulnerable `uuid@8.3.2`; the audit fix points to `node-cron@4.5.0`, which is a breaking upgrade and needs compatibility testing.
- Address dev dependency audit findings separately. Full `npm audit` reported issues through test/build tooling, including `@babel/core`, `handlebars`, `js-yaml`, `minimatch`, and `picomatch`.

## Correctness

- Prevent overlapping executions for the same cron path. The scheduled async callback currently starts a new request even if the previous run is still in flight.
- Add a configurable request timeout using `AbortController`. A hung endpoint can otherwise keep requests open indefinitely.
- Build endpoint URLs with `new URL(job.path, baseUrl).toString()` instead of string concatenation. This avoids malformed double-slash URLs and makes path handling explicit.
- Validate cron job entries loaded from `vercel.json`, not just the top-level `crons` array. Each job should require a string `path`, string `schedule`, and probably a path beginning with `/`.
- Update `executeAll()` stats to set `totalJobs`, or document that `totalJobs` only reflects scheduled watch-mode jobs. Current tests assert it stays `0`, but that is surprising for one-shot execution.

## API And Docs

- Escape regex metacharacters in `filterJobs()` before expanding `*`. Current filters are treated as regexes accidentally, so characters like `.`, `+`, `?`, and `[` can overmatch or break matching.
- Update README and API docs to describe `verbose` as `0 | 1 | 2` or `number`, not `boolean`.
- Align package naming across docs and manifests. The README install command mentions `@bedev.io/nextjs-crons`, while the current `package.json` name is `nextjs-crons`.
- Clarify that the secret name used by this package is `CRON_SECRET`, not `CRON_TOKEN`.

## Test Coverage

- Add tests for missing `CRON_SECRET` in the README/example auth helper if that helper becomes shared code.
- Add tests for URL joining with base URLs that do and do not end in `/`.
- Add tests for filter patterns containing regex metacharacters.
- Add tests for overlapping cron prevention and timeout behavior if those controls are implemented.
