# Working in this repository

## Labels

The label vocabulary is [.github/labels.json](.github/labels.json). When to use each label is
described in the
[organization label standard](https://github.com/synchain-oss/ci-workflows/blob/main/labels/README.md).
Do not create labels on GitHub that are not in the vocabulary.

- When an agent opens an issue: exactly one `type/` and exactly one `prio/`. Do not add
  `status/needs-triage`; it is reserved for issue forms.
- A review finding deferred to later gets its own issue, with `source/review` added.
- A pull request also gets exactly one `type/` and one `prio/`, copied from the linked issue
  when there is one.
