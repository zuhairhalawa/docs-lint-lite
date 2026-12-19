# Good fixture

The files in this folder must pass both checks with the bundled default
configuration. The self-test workflow runs the action on them and expects success.

- [Setup guide](guide.md)
- [Install section of the setup guide](guide.md#install)
- [A heading with a comma in it](guide.md#install-the-cli-step-by-step)
- [Nested page](nested/page.md)
- [Notes, further down this page](#notes)
- [The second "Usage" heading on this page](#usage-1)
- [An external link, which the offline check skips](https://example.com/docs)

## Notes

The default configuration switches off the line-length rule, so this sentence can keep going well past eighty characters without a finding.

Line one<br>
line two, joined with an allowed HTML element.

<details>
<summary>Allowed HTML elements</summary>

Text inside an allowed element.

</details>

## Example

### Usage

```bash
echo "A fenced code block with a language"
```

## Another example

### Usage

The same heading text is allowed under a different parent heading.
