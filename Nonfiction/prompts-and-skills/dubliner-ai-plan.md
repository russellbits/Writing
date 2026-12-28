# Hypermedia Chatbot & Skill-Driven UI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a hypermedia-driven conversational framework (Slim PHP 8.2 + HTMX + OpenRouter) where HTML files in `/data/sessions/` are the single source of truth for conversation state, and skills (`SKILL.md` + JSON Schema + PHP fragment) drive typed UI cards.

**Architecture:** Each turn appends the user message to the session HTML, scans `/skills/*/SKILL.md`, compiles their JSON Schemas into an `anyOf` OpenRouter `response_format` union, and sends the session's parsed history to OpenRouter. The returned envelope `{narration, template, data, state_patch}` is validated, hydrated into an allowlisted card template, appended to the session HTML, and returned as HTMX fragments. Flat-file YAML entities persist world state; sessions support branching by copying HTML up to a chosen message. A dev-only Swapbook workbench (protocol under `/_swapbook`) previews each card template in any state.

**Tech Stack:** PHP 8.2+, Slim Framework 4, HTMX, OpenRouter.ai, League CommonMark, Symfony YAML, PHPUnit. Dev tool: Swapbook binary (https://github.com/Aejkatappaja/swapbook).

**Spec:** `spec/hypermedia_chatbot_skill_driven_ui_specification_v1_0.md`

## Global Constraints

- PHP >= 8.2 (local is 8.4.28); Slim Framework 4 (`slim/slim ^4`, `slim/psr7 ^1.6`).
- HTML is the single source of truth for conversation state; persistence is flat files (`.html`, `.yaml`, `.md`).
- `/data` lives above `public/` (web root) — never served directly.
- Session IDs and entity names validated against `/^[a-zA-Z0-9_-]+$/` before path resolution.
- OpenRouter payload uses `response_format: { type: "json_schema", json_schema: { name: "chat_turn", strict: true, schema: <union> } }` and `plugins: [{ id: "response-healing" }]`.
- Envelope shape: `{ narration: string, template: string, data: object|null, state_patch: object|null }`; `template` is either `"none"` or an allowlisted `skill-name/template-name` key.
- Template allowlisting: unknown template keys fall back to prose-only rendering; never pass raw LLM strings to `include`.
- XSS: template vars escaped with `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`; narration Markdown parsed with `html_input => 'strip'`.
- Routes (from spec §6): `GET /`, `GET /sessions/{id}`, `POST /sessions`, `POST /sessions/{id}/messages`, `POST /sessions/{id}/branch/{msgId}`, `DELETE /sessions/{id}`.
- Swapbook protocol endpoints under `/_swapbook`: `manifest.json`, `preview/{id}/{variant}`, `mocks/{id}/{variant}`, `mock/{id}/{variant}/{index}` (SPEC.md). Dev-only.

## Review Focus

The spec is a vision document. These input classes are implied but not explicitly pinned; each has a test in the owning task.

1. **Unknown `template` from LLM.** If OpenRouter returns a `template` string not in the allowlist, ChatController must render prose-only and never include an arbitrary file or 500. → Task 9 test.
2. **Malformed envelope / missing `narration`.** If the envelope is missing required fields or is invalid, ChatController degrades gracefully (prose-only, no crash). → Task 9 test.
3. **`data` fails its skill schema validation.** If `data` violates the selected skill's `schema.json`, ChatController renders prose-only (safe fallback), never bad HTML. → Task 9 test.
4. **Path traversal in session id / entity name.** Ids with `..`, `/`, or other non-`[a-zA-Z0-9_-]` chars are rejected before any file write. → Tasks 7/8 tests.
5. **XSS via user message / narration.** User message HTML is escaped; narration Markdown HTML input is stripped; template vars escaped. → Tasks 7/9 tests.
6. **Session missing or malformed HTML.** SessionStore treats a missing/undecodable session gracefully (empty history / create new), never throws into the page. → Task 7 test.
7. **Branch to invalid `msgId` / missing session.** Branching returns graceful no-op/404, never corrupts a file. → Task 7 test.
8. **OpenRouter network error / non-200.** ChatController returns a graceful error fragment, not a 500. → Task 9 test.

---

## File Structure

```
public/index.php                    # Slim 4 front controller + route wiring
public/assets/app.css               # Semantic CSS (light/dark, cards, indicators)
public/assets/htmx.min.js           # Local HTMX runtime
public/assets/voice-input.js        # Web Speech API mic enhancement
src/Config/settings.php             # OpenRouter key, model, paths
src/Controllers/ChatController.php  # Turn execution, envelope routing, OOB
src/Controllers/SessionController.php# List/load/create/branch/delete sessions
src/Controllers/SwapbookController.php# Dispatches /_swapbook/* to registry
src/Services/OpenRouterClient.php   # cURL wrapper for OpenRouter Chat Completions
src/Services/SkillRegistry.php      # Discover SKILL.md; build schema union + template map
src/Services/TemplateRenderer.php   # Hydrate an allowlisted skill card template
src/Services/SessionStore.php       # Read/append/branch semantic HTML sessions
src/Services/EntityStore.php        # Read/write /data/entities/*.yaml
src/Swapbook/SwapbookRegistry.php   # Swapbook protocol: manifest/preview/mocks/mock
src/Views/layout.php                # Main shell (Sidebar + Viewport + Composer)
src/Views/partials/sidebar_list.php # Session list fragment (OOB-updatable)
src/Views/partials/message_user.php # User bubble fragment
src/Views/partials/message_ai.php   # Assistant prose + hydrated card wrapper
skills/rpg-character-sheet/SKILL.md
skills/rpg-character-sheet/assets/schema.json
skills/rpg-character-sheet/assets/character_card.php
data/sessions/.gitkeep
data/entities/.gitkeep
composer.json
phpunit.xml
.gitignore
README.md
```

---

### Task 1: Project Scaffolding (git init, composer, dirs)

**Files:**
- Create: `composer.json`, `phpunit.xml`, `.gitignore`, `public/index.php` (skeleton), `data/sessions/.gitkeep`, `data/entities/.gitkeep`, `README.md`

**Interfaces:**
- Consumes: nothing.
- Produces: `composer.json` autoloads `App\` → `src/`; `phpunit.xml` test suite; `composer test` script runs PHPUnit.

- [ ] **Step 1: Init git and write `.gitignore`**

```bash
git init
```

`.gitignore` ignores `/vendor`, `.env`, `.DS_Store`, and `/data/sessions/*.html` + `/data/entities/*.yaml` (runtime state) but keeps `.gitkeep`. **Ruling:** runtime session/entity files are git-ignored so history stays clean; the example skill and code are tracked.

- [ ] **Step 2: Write `composer.json`**

```json
{
  "name": "dubliner/hypermedia-chatbot",
  "type": "project",
  "require": {
    "php": "^8.2",
    "slim/slim": "^4.12",
    "slim/psr7": "^1.6",
    "league/commonmark": "^2.4",
    "symfony/yaml": "^6.4"
  },
  "require-dev": {
    "phpunit/phpunit": "^10.5"
  },
  "autoload": { "psr-4": { "App\\": "src/" } },
  "scripts": {
    "test": "phpunit",
    "serve": "php -S localhost:8080 -t public"
  }
}
```

- [ ] **Step 3: Install dependencies**

Run: `composer install`
Expected: vendor/ populated with slim, commonmark, yaml, phpunit.

- [ ] **Step 4: Write `phpunit.xml`**

Point the suite at `tests/`, bootstrap `vendor/autoload.php`. Add `<source>` so coverage is optional.

- [ ] **Step 5: Create directory skeleton**

```bash
mkdir -p public/assets src/Config src/Controllers src/Services src/Swapbook src/Views/partials data/sessions data/entities skills
touch data/sessions/.gitkeep data/entities/.gitkeep
```

- [ ] **Step 6: Write skeleton `public/index.php`**

Minimal Slim app that returns a placeholder for `/` so `php -S` boots. Full routes wired in Task 13.

- [ ] **Step 7: Add a smoke test**

Create `tests/SmokeTest.php` asserting `true`. Run `composer test`. Expected: PASS (1 test).

- [ ] **Step 8: Commit**

```bash
git add -A && git commit -m "chore: init slim project scaffolding"
```

---

### Task 2: Config Settings

**Files:**
- Create: `src/Config/settings.php`
- Test: `tests/Config/SettingsTest.php`

**Interfaces:**
- Produces: `App\Config\settings(): array` returning keys `openrouter.api_key`, `openrouter.model`, `openrouter.base_url`, `paths.data`, `paths.skills`, `paths.sessions`, `paths.entities`, `default_model`.

- [ ] **Step 1: Write the failing test**

```php
$s = App\Config\settings();
$this->assertSame('/data/sessions', $s['paths']['sessions']);
$this->assertSame('/data/entities', $s['paths']['entities']);
$this->assertSame('/skills', $s['paths']['skills']);
$this->assertIsString($s['openrouter']['api_key']);
```

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter SettingsTest`
Expected: FAIL (function not found).

- [ ] **Step 3: Implement `App\Config\settings()`**

Return an array. Read `OPENROUTER_API_KEY` and `OPENROUTER_MODEL` from `getenv()`, defaulting `model` to `openai/gpt-4o-mini` and `base_url` to `https://openrouter.ai/api/v1`. `paths.data`, `paths.skills`, `paths.sessions`, `paths.entities` resolve under the project root (use `dirname(__DIR__, 2)`). Paths are absolute strings.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter SettingsTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Config/settings.php tests/Config/SettingsTest.php && git commit -m "feat: add config settings"
```

---

### Task 3: SkillRegistry

**Files:**
- Create: `src/Services/SkillRegistry.php`
- Test: `tests/Services/SkillRegistryTest.php` (+ fixture skill under `tests/fixtures/skills/`)

**Interfaces:**
- Produces:
  - `__construct(string $skillsDir)`
  - `discover(): array<array{name:string,description:string,template:string,dir:string}>`
  - `catalog(): array` — `[{name, description}]` for the system prompt.
  - `schemaUnion(): array` — compiled `anyOf` union incl. `none` branch.
  - `templateMap(): array<string,string>` — template key → absolute PHP path.
  - `resolveTemplate(string $key): ?string` — allowlisted path or null.

- [ ] **Step 1: Write the failing test**

Create a fixture skill with a `SKILL.md` frontmatter (`name`, `description`, `template`) and a `schema.json`. Assert `discover()` returns its name/description/template, `templateMap()` maps the key to the asset path, `resolveTemplate('rpg-character-sheet/character_card')` returns the path, and `resolveTemplate('bad/name')` returns null.

```php
$reg = new App\Services\SkillRegistry(__DIR__.'/fixtures/skills');
$d = $reg->discover();
$this->assertSame('rpg-character-sheet', $d[0]['name']);
$this->assertSame('rpg-character-sheet/character_card', $d[0]['template']);
$this->assertNotNull($reg->resolveTemplate('rpg-character-sheet/character_card'));
$this->assertNull($reg->resolveTemplate('evil/../../etc/passwd'));
```

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter SkillRegistryTest`
Expected: FAIL.

- [ ] **Step 3: Implement `SkillRegistry`**

Scan `$skillsDir/*/SKILL.md`, parse YAML frontmatter (`---` delimited) with Symfony YAML, extract `name`, `description`, `template`. Build `templateMap()` keyed by the frontmatter `template` value → absolute path of `assets/<template-basename>.php` (the template value is `skill-name/template-name`; the file is `skills/<skill-name>/assets/<template-name>.php`). Build `schemaUnion()` by reading each skill's `assets/schema.json`, wrapping each in `{ "type": "object", "properties": { "narration": {...}, "template": {...}, "data": <skillSchema>, "state_patch": {...} }, "required": ["narration","template","data"], "additionalProperties": false }` inside an `anyOf`, and appending a `none` branch (`template` const `"none"`, `data` null). `resolveTemplate()` returns the allowlisted path only if the key is exactly in `templateMap()`, else null. **Ruling:** `resolveTemplate` uses exact map lookup (no path join from user input) so traversal is impossible.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter SkillRegistryTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Services/SkillRegistry.php tests/Services/SkillRegistryTest.php && git commit -m "feat: add skill registry"
```

---

### Task 4: TemplateRenderer

**Files:**
- Create: `src/Services/TemplateRenderer.php`
- Test: `tests/Services/TemplateRendererTest.php` (+ fixture template)

**Interfaces:**
- Consumes: `SkillRegistry::resolveTemplate()`.
- Produces: `__construct(SkillRegistry $registry)`; `render(string $templateKey, array $data, string $sessionId): string` — returns hydrated HTML, or `''` when the key is not allowlisted.

- [ ] **Step 1: Write the failing test**

Fixture template echoes `$data['name']` and `$sessionId`, escaped. Assert render returns the escaped name, and that `render('unknown', [...], 'sid')` returns `''`.

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter TemplateRendererTest`
Expected: FAIL.

- [ ] **Step 3: Implement `TemplateRenderer`**

`render()` looks up the allowlisted path via `SkillRegistry::resolveTemplate()`; if null, return `''`. Otherwise extract the template into an isolated scope (`include` in a closure with `$data` and `$sessionId` in scope), capture output via `ob_start()`. **Ruling:** the template runs in a closure scope so it cannot reach outer globals; only `$data` and `$sessionId` are exposed.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter TemplateRendererTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Services/TemplateRenderer.php tests/Services/TemplateRendererTest.php && git commit -m "feat: add template renderer"
```

---

### Task 5: OpenRouterClient

**Files:**
- Create: `src/Services/OpenRouterClient.php`
- Test: `tests/Services/OpenRouterClientTest.php`

**Interfaces:**
- Consumes: nothing (injectable transport).
- Produces: `__construct(array $config, ?callable $transport = null)`; `complete(array $messages, array $schema): array` — returns decoded envelope array.

- [ ] **Step 1: Write the failing test**

Inject a fake transport that records the request and returns a canned OpenRouter JSON response. Assert `complete()` sends the right URL, headers (`Authorization`, `HTTP-Referer`, `X-Title`), body contains `response_format.type === 'json_schema'`, `plugins[0].id === 'response-healing'`, and returns the decoded envelope.

```php
$transport = function(string $method, string $url, array $headers, string $body): array {
    // assert and return [status, body]
};
$client = new App\Services\OpenRouterClient($config, $transport);
$out = $client->complete([['role'=>'user','content'=>'hi']], $schema);
$this->assertSame('none', $out['template']);
```

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter OpenRouterClientTest`
Expected: FAIL.

- [ ] **Step 3: Implement `OpenRouterClient`**

Default `$transport` uses `curl_init` with `CURLOPT_RETURNTRANSFER`, `CURLOPT_POST`, `CURLOPT_POSTFIELDS`, and headers. Build body with `json_encode` of `{model, messages, response_format:{type:'json_schema', json_schema:{name:'chat_turn', strict:true, schema}}, plugins:[{id:'response-healing'}]}`. `complete()` decodes the `choices[0].message.content` (already JSON string) and returns it as an array. If the request is non-2xx or the content is not valid JSON, throw `RuntimeException` (ChatController catches).

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter OpenRouterClientTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Services/OpenRouterClient.php tests/Services/OpenRouterClientTest.php && git commit -m "feat: add openrouter client"
```

---

### Task 6: EntityStore

**Files:**
- Create: `src/Services/EntityStore.php`
- Test: `tests/Services/EntityStoreTest.php`

**Interfaces:**
- Produces: `__construct(string $entitiesDir)`; `read(string $name): ?array`; `write(string $name, array $data): void`; `applyPatch(string $name, array $updates): void`.

- [ ] **Step 1: Write the failing test**

Assert `read('player-alden')` returns null initially, `write` then `read` round-trips, `applyPatch` merges updates, and `read('../evil')` returns null (invalid name rejected).

```php
$store = new App\Services\EntityStore($dir);
$this->assertNull($store->read('player-alden'));
$store->write('player-alden', ['hp_current'=>20]);
$this->assertSame(20, $store->read('player-alden')['hp_current']);
$store->applyPatch('player-alden', ['hp_current'=>18]);
$this->assertSame(18, $store->read('player-alden')['hp_current']);
$this->assertNull($store->read('../evil'));
```

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter EntityStoreTest`
Expected: FAIL.

- [ ] **Step 3: Implement `EntityStore`**

Validate `$name` against `/^[a-zA-Z0-9_-]+$/`; if invalid, return null (read) / no-op (write). Resolve path as `$entitiesDir/$name.yaml`. `read()` returns `null` if file missing, else Symfony YAML parse. `write()` dumps YAML. `applyPatch()` reads, merges `$updates`, writes.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter EntityStoreTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Services/EntityStore.php tests/Services/EntityStoreTest.php && git commit -m "feat: add entity store"
```

---

### Task 7: SessionStore

**Files:**
- Create: `src/Services/SessionStore.php`
- Test: `tests/Services/SessionStoreTest.php`

**Interfaces:**
- Produces:
  - `__construct(string $sessionsDir)`
  - `newId(): string`
  - `create(?string $title = null): string`
  - `exists(string $id): bool`
  - `load(string $id): string`
  - `list(): array<array{id,title,mtime,parent}>`
  - `appendUser(string $id, string $message): void`
  - `appendAssistant(string $id, array $envelope, string $renderedHtml): void`
  - `messagesForContext(string $id): array`
  - `branch(string $id, string $msgId): string`
  - `rename(string $id, string $title): void`
  - `delete(string $id): void`

- [ ] **Step 1: Write the failing test**

Cover: `create()` returns an id matching `/^[a-z0-9]{8,}$/` and writes a valid HTML file with `<html data-session-id=...>`; `appendUser` then `messagesForContext` yields one user message; `appendAssistant` yields an assistant message; `branch()` copies up to a message id and sets `data-parent-id`; `rename` updates `data-title`; `delete` removes the file; `create('../../evil')` is rejected (returns a safe id, no traversal).

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter SessionStoreTest`
Expected: FAIL.

- [ ] **Step 3: Implement `SessionStore`**

Validate `$id` and `$msgId` against `/^[a-zA-Z0-9_-]+$/` before any path use; if invalid, throw `InvalidArgumentException`. `create()` builds a new HTML doc (spec §5 format) with a fresh id, writes it. `load()` reads the file or throws if missing. `list()` globs `*.html`, extracts `data-session-id`, `data-title`, `data-parent-id`, and `filemtime`. `appendUser()` loads the DOM, appends an `<article class="msg msg-user">` with `data-role="user"`, `data-timestamp`, escaped body, writes back. `appendAssistant()` appends `<article class="msg msg-assistant">` with `.msg-narration` (rendered Markdown) and `.msg-card` (hydrated HTML) plus a `<script type="application/json" class="msg-raw-envelope">` with the raw JSON. `messagesForContext()` parses with `DOMDocument`, iterates `.msg` articles, builds `[{role, content}]` — user content from `.msg-body` text, assistant content from `.msg-raw-envelope` JSON (fallback to narration text). `branch()` copies the source doc, truncates to the article with the given id (removing later siblings), sets `data-parent-id` and `data-branch-point`, writes a new id. **Ruling:** uses `DOMDocument::loadHTML`; on failure treats as empty history (see Review Focus #6) rather than throwing into the page.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter SessionStoreTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Services/SessionStore.php tests/Services/SessionStoreTest.php && git commit -m "feat: add session store"
```

---

### Task 8: Views (layout + partials)

**Files:**
- Create: `src/Views/layout.php`, `src/Views/partials/sidebar_list.php`, `src/Views/partials/message_user.php`, `src/Views/partials/message_ai.php`

**Interfaces:**
- Consumes: `SessionStore::list()`, `TemplateRenderer`.
- Produces: `layout.php` takes `$title`, `$sessionId`, `$sessions`, `$model`; `message_user.php` takes `$message`; `message_ai.php` takes `$narration`, `$cardHtml`, `$sessionId`.

- [ ] **Step 1: Write the failing test**

Render `message_user.php` with `<script>alert(1)</script>` in the message; assert the output escapes it (no literal `<script>`). Render `message_ai.php` with a `$cardHtml`; assert it appears in `.msg-card`.

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter ViewsTest`
Expected: FAIL.

- [ ] **Step 3: Implement the views**

`layout.php` is the full shell (sidebar `<aside id="sidebar">` with New Chat button + `<nav id="session-list">`, `<main id="chat-workspace">` with header (title, model select `name="model"`), `<section id="chat-log">`, `<div id="turn-spinner" class="htmx-indicator">`, `<form id="composer">` with auto-expanding textarea + mic button). `sidebar_list.php` renders session `<a>` items (branch indicator if `data-parent-id`). `message_user.php` escapes body. `message_ai.php` wraps narration (escaped Markdown HTML) in `.msg-narration` and `$cardHtml` in `.msg-card`, plus the "Branch from here" button (`hx-post="/sessions/{id}/branch/{msgId}"`). Use `htmlspecialchars` everywhere.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter ViewsTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Views && git commit -m "feat: add views"
```

---

### Task 9: ChatController

**Files:**
- Create: `src/Controllers/ChatController.php`
- Test: `tests/Controllers/ChatControllerTest.php`

**Interfaces:**
- Consumes: `OpenRouterClient`, `SkillRegistry`, `TemplateRenderer`, `SessionStore`, `EntityStore`, `Config`.
- Produces: `__construct(...)`; `turn(string $sessionId, string $message, string $model = null): array` — returns `['html' => <assistant article fragment>, 'oob' => <optional sidebar OOB fragment>]`.

- [ ] **Step 1: Write the failing test**

Inject fakes for OpenRouterClient (return a canned envelope), SessionStore, EntityStore. Assert `turn()` appends the user message, calls OpenRouter with a compiled schema and the session's history, hydrates the card, appends the assistant article, applies `state_patch` via EntityStore, and returns HTML containing the narration and card. Also cover the Review Focus cases:
- unknown `template` → prose-only, no crash;
- missing `narration` → graceful prose-only;
- `data` failing schema → prose-only;
- OpenRouter throwing → graceful error fragment.

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter ChatControllerTest`
Expected: FAIL.

- [ ] **Step 3: Implement `ChatController`**

`turn()`:
1. `SessionStore::appendUser($sessionId, $message)`.
2. Build `$messages = SessionStore::messagesForContext($sessionId)`.
3. Build system prompt: skill catalog + active skill instructions from `SkillRegistry::catalog()`.
4. `$schema = SkillRegistry::schemaUnion()`; call `OpenRouterClient->complete($messages, $schema)` → `$envelope`.
5. Validate: if `template` not `"none"` and not resolvable → set to `"none"`. If `data` set but fails schema → set `data = null`. If `narration` missing/not string → empty string.
6. Render narration Markdown via League CommonMark with `html_input => 'strip'`.
7. `$cardHtml = TemplateRenderer->render($envelope['template'], $envelope['data'] ?? [], $sessionId)`.
8. `SessionStore::appendAssistant($sessionId, $envelope, $cardHtml)`.
9. If `state_patch` present, `EntityStore->applyPatch($state_patch['entity'], $state_patch['updates'])`.
10. Build the assistant `<article>` fragment and return `['html' => $fragment, 'oob' => '']`.

Wrap the OpenRouter call and rendering in try/catch: on `RuntimeException`, append a graceful error `<article class="msg msg-assistant msg-error">` and return it, never 500.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter ChatControllerTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Controllers/ChatController.php tests/Controllers/ChatControllerTest.php && git commit -m "feat: add chat controller"
```

---

### Task 10: SessionController

**Files:**
- Create: `src/Controllers/SessionController.php`
- Test: `tests/Controllers/SessionControllerTest.php`

**Interfaces:**
- Consumes: `SessionStore`, `TemplateRenderer`.
- Produces: `index()`, `show(string $id)`, `create()`, `branch(string $id, string $msgId)`, `delete(string $id)`. Each returns an HTTP `ResponseInterface` (PSR-7) or a `[status, headers, body]` tuple for the app to render.

- [ ] **Step 1: Write the failing test**

Assert `create()` returns a new session id and the sidebar list fragment; `show()` returns the session's article stream; `branch()` creates a child with `data-parent-id`; `delete()` removes and returns the refreshed sidebar list; `show('nope')` handles missing session gracefully (404/empty, no throw).

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter SessionControllerTest`
Expected: FAIL.

- [ ] **Step 3: Implement `SessionController`**

`index()` renders `layout.php` with the most recent session. `show()` loads the session HTML and returns the `.msg` articles (or an empty state). `create()` calls `SessionStore->create()`, returns the refreshed `#chat-workspace`/sidebar. `branch()` validates ids, calls `SessionStore->branch()`, switches workspace. `delete()` calls `SessionStore->delete()` and returns the updated `#session-list`. Wrap in try/catch; invalid/missing sessions return a 404 response.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter SessionControllerTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Controllers/SessionController.php tests/Controllers/SessionControllerTest.php && git commit -m "feat: add session controller"
```

---

### Task 11: Frontend Assets (CSS, HTMX, Voice Input)

**Files:**
- Create: `public/assets/app.css`, `public/assets/htmx.min.js`, `public/assets/voice-input.js`

**Interfaces:**
- Produces: `app.css` (light/dark, `.ui-card`, `.msg`, `.msg-user`, `.msg-assistant`, `.msg-narration`, `.msg-card`, `.htmx-indicator`), `htmx.min.js` (local copy), `voice-input.js` (~40 lines, Web Speech API).

- [ ] **Step 1: Write the failing test**

A headless test (or `node` if available) asserting `voice-input.js` contains no `eval`, uses `webkitSpeechRecognition`/`SpeechRecognition` check, and hides the mic button when unsupported. **Ruling:** keep this a static content check; full browser behavior is out of scope for unit tests and exercised via the Swapbook preview + manual run.

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter AssetsTest`
Expected: FAIL.

- [ ] **Step 3: Implement the assets**

Download `htmx.min.js` (e.g. from unpkg `htmx.org@1.9.12`) into `public/assets/`. Write `app.css` with the semantic card/message layout, light/dark `prefers-color-scheme`, and `.htmx-indicator` (hidden by default, shown while a request is in flight). Write `voice-input.js`: check `window.SpeechRecognition || window.webkitSpeechRecognition`; if unsupported leave `#mic-btn` hidden; else show it and wire click to toggle `SpeechRecognition` with `interimResults = true`, streaming into `#prompt-input`, setting `aria-pressed`, and an ARIA live region.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter AssetsTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add public/assets && git commit -m "feat: add frontend assets"
```

---

### Task 12: Example Skill (rpg-character-sheet)

**Files:**
- Create: `skills/rpg-character-sheet/SKILL.md`, `skills/rpg-character-sheet/assets/schema.json`, `skills/rpg-character-sheet/assets/character_card.php`

**Interfaces:**
- Consumes: `SkillRegistry` (discovers it).
- Produces: a discoverable skill with template key `rpg-character-sheet/character_card`.

- [ ] **Step 1: Write the failing test**

Assert `SkillRegistry` (pointed at the real `skills/`) discovers `rpg-character-sheet`, resolves its template, and `schemaUnion()` includes its `data` schema and a `none` branch.

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter SkillRegistryTest`
Expected: FAIL.

- [ ] **Step 3: Implement the skill files**

`SKILL.md` with YAML frontmatter (`name`, `description`, `template: rpg-character-sheet/character_card`) and "When to Use" / "Field Rules" sections per spec §3. `schema.json` exactly as spec §3 (name, class_level, hp_current, hp_max, ac, stats, status_effects). `character_card.php` as spec §3, using `htmlspecialchars`, `$data`, `$sessionId`, and the `hx-post` Roll Perception button.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter SkillRegistryTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add skills/rpg-character-sheet && git commit -m "feat: add rpg-character-sheet example skill"
```

---

### Task 13: Swapbook Workbench

**Files:**
- Create: `src/Swapbook/SwapbookRegistry.php`, `src/Controllers/SwapbookController.php`, `src/Swapbook/skills_stories.php` (registration helper)
- Test: `tests/Swapbook/SwapbookRegistryTest.php`

**Interfaces:**
- Consumes: `SkillRegistry`, `TemplateRenderer`.
- Produces: `SwapbookRegistry::register(string $name, array $variants, string $group='', string $docs='')`, `::mock(string $route, callable $render, int $status=200)`, `::handle(string $method, string $path, array $query): array{status, contentType, body}`. `SwapbookController::dispatch(string $method, string $path, array $query)` returns a PSR-7 response.

- [ ] **Step 1: Write the failing test**

Register a story with variants (empty, populated, error) and a mock. Assert `handle('GET','/_swapbook/manifest.json',[])` returns JSON listing the story and variants; `handle('GET','/_swapbook/preview/<id>/<variant>', ['name'=>'Alden'])` returns the rendered HTML; `handle('GET','/_swapbook/mocks/<id>/<variant>',[])` lists the mock; `handle('GET','/_swapbook/mock/<id>/<variant>/0',[])` returns the mock HTML.

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter SwapbookRegistryTest`
Expected: FAIL.

- [ ] **Step 3: Implement `SwapbookRegistry` and controller**

`SwapbookRegistry` implements the protocol (SPEC.md): `manifest.json` returns `{htmxSrc, cssSrc, jsSrc, stories:[{id,name,group,variants:[{name,controls,docs,play}]}]}`; `preview/{id}/{variant}` finds the variant and calls its render callable with coerced controls from the query; `mocks/{id}/{variant}` lists declared mocks; `mock/{id}/{variant}/{index}` returns the mock render (with its status). Variant render is `callable(array $args): string`. `SwapbookController` maps `/_swapbook/*` requests into `handle()` and returns a `ResponseInterface`. `skills_stories.php` registers one story per skill card template: a "populated" variant rendering the card with sample `$data` from the schema, an "empty" variant with minimal data, and an "error" variant (mock a 422 on the card's `hx-post` route). **Ruling:** this is dev-only tooling; mount it only when `APP_ENV !== 'production'`.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter SwapbookRegistryTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add src/Swapbook src/Controllers/SwapbookController.php tests/Swapbook && git commit -m "feat: add swapbook workbench"
```

---

### Task 14: Wire Routes in `public/index.php`

**Files:**
- Modify: `public/index.php`

**Interfaces:**
- Consumes: all controllers.

- [ ] **Step 1: Write the failing test**

A smoke test asserting the Slim app boots and `GET /` returns a 200 with the layout shell; `POST /sessions` returns 200 and creates a session; unknown routes return 404.

- [ ] **Step 2: Run to verify it fails**

Run: `composer test -- --filter RoutesTest`
Expected: FAIL.

- [ ] **Step 3: Implement route wiring**

Build the Slim App, register routes per spec §6. Wire `/_swapbook/*` to `SwapbookController::dispatch` (dev-only). Use the container to inject services with config from `settings()`. Serve static assets from `public/assets`. Register the routes to return HTMX fragments / full pages as specified.

- [ ] **Step 4: Run to verify it passes**

Run: `composer test -- --filter RoutesTest`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add public/index.php tests/RoutesTest.php && git commit -m "feat: wire routes"
```

---

### Task 15: README & Dev Run Instructions

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: nothing.

- [ ] **Step 1: Write README**

Document the architecture (brief), how to run (`composer serve`), how to add a skill (SKILL.md + schema.json + template), how to set `OPENROUTER_API_KEY`, and how to use Swapbook (install binary, run `swapbook --target :8080`, open `http://localhost:7007/__sb/` to preview cards).

- [ ] **Step 2: Verify docs match reality**

Run: `composer test` (green) and `composer serve` boots.
Expected: tests pass; server starts.

- [ ] **Step 3: Commit**

```bash
git add README.md && git commit -m "docs: add README"
```

---

## Execution Handoff

Plan complete. This is one cohesive subsystem (the framework), so a single plan. **Rulings made during planning** (verify against the spec before building):
- Session/entity runtime files are git-ignored; only code + example skill tracked.
- `resolveTemplate` uses exact allowlist lookup, never joins user input to a path.
- Swapbook is dev-only, mounted when `APP_ENV !== 'production'`.
- No subagent tool is available in this harness, so **native execution** is the recommended path.

**Self-review:** Spec coverage — every section (§1–§8) maps to a task: architecture/flows → Tasks 1, 9, 14; directory layout → Task 1; skill package → Tasks 3, 12; OpenRouter envelope → Tasks 5, 9; HTML-as-state & branching → Task 7; routes → Task 14; frontend/voice → Tasks 8, 11; security → Tasks 3, 4, 6, 7, 9; Swapbook → Task 13. Review Focus items each get a test in the owning task.
