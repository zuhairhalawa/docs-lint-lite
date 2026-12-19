# Bad fixture

The files in this folder must fail both checks. The self-test workflow runs the
action on them and expects failure. Every problem below is deliberate.

### Skipped heading level

The heading above jumps from level 1 to level 3 (markdownlint MD001).

```
A fenced code block without a language (markdownlint MD040).
```

- [A page that does not exist](missing-page.md)
- [An anchor that the guide does not have](guide.md#installation)
