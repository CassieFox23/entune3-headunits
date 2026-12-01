# Working on entune3-headunits

Read this before changing anything. The README says what the notes are for.

## Layout

These are notes, not code. Nothing here builds or runs.

| Part | Holds |
|---|---|
| `README.md` | the short version, the page list, the open questions and the dead ends |
| `docs/*.md` | one page per subject: `identify`, `check-your-unit`, `updates`, `software`, `software-information`, `chips`, `related`, `rights`, `diagrams`, `glossary`, and `sources`, the reference list every page cites |
| `docs/diagrams/` | each diagram as an explorable `.html` file with a `.png` beside it |
| `out/` | git-ignored work folders for the diagrams; never committed |
| `DISCLAIMER.md`, `CONTRIBUTING.md`, `AI_POLICY.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `ROADMAP.md`, `MILESTONES.md`, `CHANGELOG.md` | the repo's own rules and history |

## Rules

1. **A source on every claim.** Each fact links to its entry in `docs/sources.md`, an APA 7 reference list. A new source gets an entry there, with the UTC time it was read (`Read 2026-11-25 03:32 UTC.`) and what it was used for. Dates printed on a document are written like `20 July 2018`.
2. **Say what wasn't checked.** A claim nobody checked says so in the same sentence. A guess is never written as a fact, and "I don't know" is an allowed answer. New text names its grade in the four words `docs/sources.md` defines: seen on a real unit, read in a document, secondhand, or worked out. The pages on the units themselves (identify, updates, software, software-information, chips, rights and related) each end with a "How each part is known" table that grades their parts.
3. **Nothing Toyota's to give away.** No firmware, no update files, no keys, no Toyota code and no chip manuals. From an update file, print only what describes it: header fields and offsets, part names, version strings, release notes, sizes, a few file and voice names, a certificate's subject and the file's SHA-256 hash. Nothing from its unreadable or scrambled parts goes in, beyond the first two bytes of one payload already in `docs/updates.md`. From a document, quote a short passage and link to it.
4. **Other people's files are read, never run.** An update file, an archive or someone's tool is opened in an empty scratch folder outside the repo and read with static tools only. Nothing from it is installed, built or run on the machine doing the work.
5. **No personal details.** No VINs, number plates, owners' names, home paths, user names, host names or email addresses in any file, picture, commit message or commit author line. Photos of someone's car or of a used part stay out of the repo; cite the listing instead.
6. **Plain words.** Short sentences, everyday words, and a term explained the first time it's used. Tables when a comparison is easier to see than read.
7. **Diagrams** are made with archify, kept as `.html` plus `.png` in `docs/diagrams/`, with their work folders in `out/`. A diagram that disagrees with the text gets fixed or marked as a snapshot, never left silent. The one chart, `docs/entropy-map.png`, is drawn with matplotlib from REA's measurements, and the page that shows it says so.
8. **Commits.** One per piece of work, staged by named path, and the message says what changed and why. Never push.
9. **A human owner.** Every change belongs to a named person who answers for it ([AI_POLICY.md](AI_POLICY.md)). An agent never posts in Discussions or anywhere else on its own.

## Checking your work

Every relative link and `#anchor` in the Markdown resolves:

```sh
python3 -I - <<'EOF'
import os, re
def anchors(path):
    return {re.sub(r'[^\w\- ]', '', m.group(1).strip().lower()).replace(' ', '-')
            for m in re.finditer(r'^#+\s+(.*)$', open(path, encoding='utf-8').read(), re.M)}
pages = [f for f in os.listdir('.') if f.endswith('.md')] + ['docs/' + f for f in os.listdir('docs') if f.endswith('.md')]
bad = 0
for page in pages:
    for link in re.findall(r'\]\(([^)\s]+)\)', open(page, encoding='utf-8').read()):
        if link.startswith(('http:', 'https:', 'mailto:')):
            continue
        path, _, frag = link.partition('#')
        target = os.path.normpath(os.path.join(os.path.dirname(page), path)) if path else page
        if not os.path.exists(target) or (frag and target.endswith('.md') and frag not in anchors(target)):
            print(page, link)
            bad += 1
print('broken links:', bad)
EOF
```

Nothing personal slipped in. Clean when it prints nothing:

```sh
git grep -n -I -E '/home/|/Users/|192\.168\.' HEAD -- ':!LICENSE' ':!AGENTS.md'
git grep -n -I -w -E '[A-HJ-NPR-Z0-9]{17}' HEAD -- '*.md' '*.yml'
```

The second is the shape of a VIN, so it can also catch a long part or file name. Read each hit.
