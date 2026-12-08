# Hi, I'm Alexandra 👋

Computer Science student at Titu Maiorescu University (Bucharest). I work mostly with **Java & Spring Boot** and **Python**, and I'm currently contributing to **WordPress** through the [WordPress Credits](https://learn.wordpress.org/course/wordpress-credits-intro-to-contribution/) program (Nov 2026 – Jan 2027).

🔗 WordPress.org profile: [@radulescualexandra5](https://profiles.wordpress.org/radulescualexandra5/)  
📝 Blog with every contribution, step by step (in Romanian): [alexandraradulescu5.wordpress.com](https://alexandraradulescu5.wordpress.com/) · [full list](https://alexandraradulescu5.wordpress.com/toate-contributiile/)

## 🧪 WordPress contributions

### Patch testing & bug reproduction (Test Team)
| Date | Where | What | Result |
|---|---|---|---|
| 2026-12-05 | [Gutenberg #88045](https://github.com/WordPress/gutenberg/pull/88045#issuecomment-7439916835) | AnglePickerControl indicator in forced colors mode (a11y) | ✅ fix works, tested in the Site Editor |
| 2026-12-05 | [Gutenberg #88043](https://github.com/WordPress/gutenberg/pull/88043#issuecomment-7439614575) | Color swatches in forced colors / High Contrast mode (a11y) | ✅ fix works, out-of-scope issues noted |
| 2026-12-04 | [Gutenberg #87995](https://github.com/WordPress/gutenberg/pull/87995) | Snackbar: long words overflow at 320px (WCAG 1.4.10 Reflow) | ✅ before/after, desktop + mobile |
| 2026-12-04 | [Gutenberg #87998](https://github.com/WordPress/gutenberg/pull/87998) | Notes date: keyboard access + site timezone (WCAG 2.1.1) | ✅ first test report on the PR |
| 2026-12-04 | [Gutenberg #80264](https://github.com/WordPress/gutenberg/pull/80264) | Justify text alignment on paragraphs | ✅ covered steps not tested before |
| 2026-12-04 | [Trac #66145](https://core.trac.wordpress.org/ticket/66145) | WooCommerce product list missing after WP 7.1.1 | 🔍 not reproducible on a clean site |
| 2026-12-04 | [Trac #45750](https://core.trac.wordpress.org/ticket/45750) | Twenty Nineteen mobile submenu navigation | 🐞 reproduced |

### Unit tests (PHPUnit, WordPress core)
- [wordpress-develop #12570](https://github.com/WordPress/wordpress-develop/pull/12570#issuecomment-7415583392): mutation check on `get_dirsize()`; wrote 2 new multisite tests that catch the missing `/sites` exclusion.
- Reviewed 5 PRs adding PHPUnit tests: [#65650](https://core.trac.wordpress.org/ticket/65650) `status_header()`, [#65651](https://core.trac.wordpress.org/ticket/65651) `get_temp_dir()`, [#65653](https://core.trac.wordpress.org/ticket/65653) `wp_get_update_php_url()`, [#65654](https://core.trac.wordpress.org/ticket/65654) `get_dirsize()`, [#65655](https://core.trac.wordpress.org/ticket/65655) `wp_die()`.

### AI Team
- [AI Team Handbook](https://make.wordpress.org/ai/handbook/): reported a broken link, outdated meeting info and missing wp-bench docs in #core-ai.
- [wp-bench](https://github.com/WordPress/wp-bench) ([issue #96](https://github.com/WordPress/wp-bench/issues/96)): ran the official WordPress AI benchmark with a local model (Ollama, qwen2.5-coder 7B) and documented setup issues.
  - 180 of 350 tests: **37 passed (20.6%)**, ~25 s per test on CPU.
  - Strong on classic PHP APIs (cron 4/7, hooks 4/8, caching 4/9); 0 passes on newer APIs (HTML API 0/10, Interactivity API 0/11, block bindings 0/6).

### Openverse
- [Openverse #1657](https://github.com/WordPress/openverse/issues/1657): adding code coverage (pytest-cov) to the catalog. *In progress.*

## 🛠️ Tools I've been using
PHP · PHPUnit · Python · pytest · Docker · WSL · WordPress Playground · Storybook · Chrome DevTools · GitHub · Trac
