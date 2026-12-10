# Indexability Audit

- Site: `https://cubicle.co.id`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 3 |
| WORTHY | 0 |
| FIX-FIRST | 0 |
| NOT-INDEXABLE | 3 |
| Hard failures | 3 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 70 | NOT-INDEXABLE | canonical, sitemap, indegree, title |
| `/wp-content/uploads/wp-file-manager-pro/fm_backup/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/wpforms/cache/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
