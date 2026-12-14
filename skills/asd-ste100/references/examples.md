# ASD-STE100 Before and After Examples

Use these examples when checking or rewriting technical prose.

## 1. State the answer first

- **Before:** Looking through the logs and checking the database config, it seems like the connection pool ran out of slots, so the API timed out.
- **After:** The API timed out because the database connection pool ran out of slots.

## 2. Use short, direct sentences

- **Before:** In order to make sure that the environment variables are properly loaded before you start running the local development server, you will want to copy the example file.
- **After:** Copy `.env.example` to `.env` before you start the local server.

## 3. Use active voice

- **Before:** The migration script must be executed by the developer before deployment.
- **After:** Run the migration script before you deploy.

## 4. Limit instructions to 20 words per sentence

- **Before:** Open the configuration file in your editor, locate the `timeout` field under the `server` block, change the value to `30000`, and save the file. (26 words)
- **After:**
  1. Open the configuration file.
  2. Set `server.timeout` to `30000`.
  3. Save the file.

## 5. Limit descriptions to 25 words per sentence

- **Before:** The worker service polls the Redis queue every five seconds to check for pending email jobs, processes each job in a transaction, and writes failed attempts to the dead-letter table for manual review. (33 words)
- **After:** The worker polls the Redis queue every five seconds for pending email jobs. It runs each job in a transaction. Failed jobs move to the dead-letter table.

## 6. Use one action per instruction

- **Before:** Install dependencies and run the test suite.
- **After:**
  1. Install dependencies: `npm install`
  2. Run tests: `npm test`

## 7. State risks before actions

- **Before:** Run `git reset --hard HEAD~1`. Warning: this deletes all uncommitted changes permanently.
- **After:** **Warning:** This command permanently deletes all uncommitted changes. Run `git reset --hard HEAD~1`.

## 8. Use consistent terminology

- **Before:** Create a new **workspace**. Then open the **project folder** and edit the **repo** config.
- **After:** Create a new **workspace**. Open the **workspace** and edit the **workspace** config.

## 9. Eliminate unnecessary explanations

- **Before:** As you may already know, TypeScript is a strongly typed language that helps catch bugs early, so we should run the type checker now.
- **After:** Run the type checker: `npm run typecheck`

## 10. State uncertainties explicitly

- **Before:** The build should pass on Windows as well.
- **After:** The build passed on macOS. I did not test it on Windows.

## 11. Provide additional details only when requested

- **Before:** Use `POST /api/tokens` to create a token. *(followed by 4 paragraphs on JWT signing, rotation schedules, and OAuth history)*
- **After:** Use `POST /api/tokens` to create a token. Ask if you want payload fields or error codes.

## 12. Do not repeat information

- **Before:** Set `PORT=3000` in `.env`. The server listens on port 3000 when `PORT=3000` is configured in your environment file.
- **After:** Set `PORT=3000` in `.env` to make the server listen on port 3000.

## Quick review checklist

- [ ] Answer appears in the first sentence.
- [ ] Every instruction sentence has 20 words or fewer.
- [ ] Every description sentence has 25 words or fewer.
- [ ] Every sentence uses active voice.
- [ ] Each instruction contains exactly one action.
- [ ] Every risk or warning appears before its action.
- [ ] One term maps to one concept throughout.
- [ ] No filler, hedging, or repeated facts remain.
- [ ] Unverified assumptions are stated explicitly.
