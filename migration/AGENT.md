# Migration mission
Target: v0.1.0-alpha
Read migration/sources.json. Clone target and all 17 sources in a restricted local workspace. Do not modify sources.
1. Inventory all branches, tags, HEAD SHAs, LFS objects, submodules, licenses and sizes.
2. Scan all reachable history for secrets and sensitive data; review redistribution rights. Block publication on findings. Do not push unsanitized history or logs containing secrets.
3. Import each cleared default branch with git subtree add --prefix=legacy/<repo> <local-source> <branch> (without --squash). Preserve other cleared refs under namespaced refs or a controlled archive; verify reachability. Never silently discard branches or LFS objects.
4. Verify source and imported tree hashes, provenance, counts and history. Keep workflows disabled until reviewed. Document conflicts and dependencies.
5. Build integration architecture separately; run tests and report failures. No destructive deduplication.
6. Push a migration branch only after security and license gates pass. Open PR with evidence and acceptance criteria. Do not tag a release until acceptance.
Report per-source PASS/BLOCKED, exact commit SHAs, remaining work and rollback instructions. No claims of completion without evidence.
