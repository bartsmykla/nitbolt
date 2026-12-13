<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/nitbolt-on-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/nitbolt-on-light.svg">
    <img src="assets/brand/nitbolt.svg" alt="Nitbolt" width="380">
  </picture>
</h1>

<p align="center"><strong>A fast, extensible linter for multiple&nbsp;languages</strong></p>

<p align="center">
  <a href="https://github.com/bartsmykla/nitbolt/issues">Issues</a> &nbsp;·&nbsp;
  <a href="https://github.com/bartsmykla/nitbolt/pulls">Pull requests</a> &nbsp;·&nbsp;
  <a href="assets/README.md">Artwork guide</a>
</p>

> [!NOTE]
> Nitbolt is in early development. The first release will check Go code.

## Design goals

- **Speed** - Give developers feedback after each edit, even in large projects
- **Custom rules** - Let teams add checks for their own APIs and code conventions
- **One tool** - Check projects that combine Go with other languages

## Propose a rule

[Open an issue](https://github.com/bartsmykla/nitbolt/issues/new) with a short code sample, the problem and a correction

In Go, `strings.TrimSpace` returns the trimmed string. Use the result to update `name`.

```diff
- strings.TrimSpace(name)
+ name = strings.TrimSpace(name)
```
