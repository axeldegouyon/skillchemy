# LICENSE

1. **Choose the license.**
   - If a manifest declares one (`license` field, classifiers), use that SPDX id: the project already decided.
   - Otherwise this is the owner's legal call, so ask the user once, offering MIT (permissive, simplest), Apache-2.0 (permissive, with a patent grant) and GPL-3.0 (copyleft). If no one is there to answer, use MIT and say so prominently in the report.
2. **Copyright holder and year**: manifest author → `git config user.name` → ask/placeholder. Year = current year.
3. **Use the exact canonical text.** License text is legal text, so never write it from memory or paraphrase it. Get it from GitHub's licenses API, then fill in year and holder:
   ```bash
   gh api /licenses/mit --jq .body        # or: curl -s https://api.github.com/licenses/mit | jq -r .body
   ```
   Replace `year` / `fullname` (MIT, BSD) or the equivalent markers. Apache-2.0 and GPL texts are used as-is (no holder in the body). If the API is unreachable and the license is MIT, the text below is canonical; for anything else, stop and tell the user you couldn't fetch it rather than guessing.
4. If a manifest's `license` field is missing or disagrees with the file, mention it in the report; don't silently edit manifests.

Canonical MIT text (fallback only): `assets/LICENSE`.
