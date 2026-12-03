# AssertJ User Guide

> [!NOTE]
> This repository is archived. The AssertJ User Guide has moved to https://docs.assertj.dev/ and its
> sources to the repositories of the AssertJ modules.

This project contains the AsciiDoc sources of the old single-page guide that was available at
https://assertj.github.io/doc/.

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
