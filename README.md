# AssertJ User Guide

[![Github CI status](https://github.com/assertj/doc/workflows/CI/badge.svg)](https://github.com/assertj/doc/actions?query=workflow%3ACI)

The AssertJ User Guide has moved to https://docs.assertj.dev/ and its sources to the repositories of the
AssertJ modules.

https://assertj.github.io/doc/ now only serves `redirect/index.html`, which sends each anchor of the old
single-page guide to its page on the new site. The targets are pinned to the versions that were
current at the time of the move.

## Structure

- `src/docs/asciidoc`: AsciiDoc files
- `src/test/java`: Java test source code that can be included in the AsciiDoc files
- `src/test/resources`: Classpath resources that can be included in the AsciiDoc files or
  used in tests

## Usage

### Generate AsciiDoc

This following Gradle command generates the HTML version of the User Guide as
`build/docs/asciidoc/user-guide/index.html`.

```bash
gradlew asciidoctor
```
