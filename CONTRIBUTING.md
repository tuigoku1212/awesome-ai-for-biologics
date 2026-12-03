# Contributing

Thanks for helping keep this list accurate. Its value rests on one rule: **every entry is verified against a primary record before it is added.** Nothing goes in from memory.

## What belongs here

An entry must meet all of these:

1. **On topic.** Machine learning for antibodies, proteins or other biologics (therapeutic proteins, nanobodies, peptides, enzymes used as drugs). General protein ML belongs only if it is routinely used in biologics work (for example protein language models or structure predictors).
2. **A citable, public source.** One of:
   - a peer-reviewed paper (link the DOI),
   - a public preprint on arXiv or bioRxiv,
   - the official repository of a method that has such a paper,
   - the official site of a database or tool, together with its citable paper where one exists.
3. **Verifiable.** Title, year and venue match the primary record, and every URL resolves.
4. **Factual.** The description says what the work is and why it matters in one sentence, without marketing language. Claims such as hit rates or accuracy figures must come from the paper's abstract and be attributed as self-reported where they are.
5. **Public literature only** in *Formulation & manufacturability*: no proprietary, confidential or unpublished methods or data.
6. **Not a duplicate** of an existing entry.

Not accepted: blog posts or press releases as the primary source, forks or third-party re-implementations (unless the re-implementation is itself the subject), unmaintained mirrors, commercial product pages without a paper, and anything you cannot verify.

## Entry format

One line per entry:

```markdown
- 📄 [Exact title or tool name](canonical URL) — one factual sentence on what it is and why it matters. *(Year · venue · code link if any)*
```

- Icons: 📄 paper · 💻 code · 🗃️ dataset/database · 🧰 tool.
- Use canonical URLs: `https://doi.org/<doi>`, `https://arxiv.org/abs/<id>`, the official GitHub repository, or the official database site.
- For databases and tools, link the site or repository and put the citable paper link (`[paper]` followed by its DOI URL) in the brackets.
- Year is the year of the cited record (first version for preprints).
- Mark licences that restrict commercial use, or that carry notable conditions, with ⚠️ inside the brackets, and say what the restriction is. Read the licence from the repository's `LICENSE` or the vendor's terms; do not guess.

## How to verify an entry

Do all of the following and keep the results for the PR description.

```bash
# 1. Metadata: copy title, year and venue from the primary record.
curl -s "https://api.crossref.org/works/10.1038/s41586-021-03819-2" | jq '.message | {title: .title[0], year: .issued["date-parts"][0][0], venue: .["container-title"][0]}'
curl -s "https://export.arxiv.org/api/query?id_list=2007.06225"                      # arXiv
curl -s "https://api.biorxiv.org/details/biorxiv/10.1101/2022.07.20.500902"          # bioRxiv

# 2. Code: confirm the repository exists, is official, and note its licence.
gh api repos/google-deepmind/alphafold --jq '{full_name, license: .license.spdx_id, archived, pushed_at}'

# 3. URLs: every link must resolve (use GET if HEAD is refused).
curl -sIL -o /dev/null -w '%{http_code}\n' "https://example.org/..."
```

Publishers often return 403 to automated clients. For a DOI that does, the Crossref record in step 1 is the verification; say so in the PR.

## `data/entries.yml`

Each README entry has a matching record in `data/entries.yml` with its section, name, url, type, year, venue and `verified_via` (which primary record the metadata was copied from, for example `crossref:10.1038/...`, `arxiv-api:2007.06225`, `biorxiv-api:10.1101/...`, `github:owner/repo`). Add or update the record in the same PR; reviewers check that the two files agree.

## Pull request checklist

- [ ] On topic and meets the inclusion criteria above.
- [ ] Title, year and venue copied from Crossref, arXiv or bioRxiv.
- [ ] Code link is the official repository and was confirmed with the GitHub API.
- [ ] Every URL returns 2xx, or is a publisher 403 on a DOI confirmed through Crossref.
- [ ] Line follows the format; one factual sentence; licence restrictions marked with ⚠️.
- [ ] Placed in the right section; no duplicate.
- [ ] `data/entries.yml` updated to match.
- [ ] Link check passes (`lychee --config lychee.toml '*.md'` locally, or the CI run on the PR).

## Corrections and removals

Open an issue or PR if an entry is wrong, a link has moved, a licence has changed, or a repository has been archived or abandoned. Entries whose sources disappear or cannot be re-verified are removed.
