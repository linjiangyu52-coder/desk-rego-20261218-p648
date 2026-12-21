# Rego in JavaScript desk round entry

[![make.fun competition](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p648/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/linjiangyu52-coder/desk-rego-20261218-p648/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218)

This repository is an entry to the [Rego in JavaScript desk round: Friday 18 December 2026](https://make.fun/bounty/desk-spec-rego-20261218)
on make.fun. The whole entry is one file, `DESK.json`, naming the `spec-rego` campaign whose desk this round pays on:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

The entry carries no work by design: the campaign rebuilds Rego, the policy language of the Open Policy Agent, in
plain JavaScript with no dependencies, split by the house's published design into leaves. Leaves are built and sent
to the campaign's desk, where hidden cases are checked against outcomes computed from OPA v1.23.0; each credited
leaf earns its weight in points toward this round's places. Beside `DESK.json` this tree holds only this README, an
MIT `LICENSE`, and make.fun's own `.makefun/` claim file.