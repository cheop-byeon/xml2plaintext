<div align="center">
    
<img src="https://raw.githubusercontent.com/ietf-tools/common/main/assets/logos/xml2rfc.svg" alt="XML2RFC" height="125" />
    
[![Release](https://img.shields.io/github/release/ietf-tools/xml2rfc.svg?style=flat&maxAge=600)](https://github.com/ietf-tools/xml2rfc/releases)
[![License](https://img.shields.io/github/license/ietf-tools/xml2rfc)](https://github.com/ietf-tools/xml2rfc/blob/main/LICENSE)
[![PyPI - Version](https://img.shields.io/pypi/v/xml2rfc)](https://pypi.org/project/xml2rfc/)
[![PyPI - Status](https://img.shields.io/pypi/status/xml2rfc)](https://pypi.org/project/xml2rfc/)
[![PyPI - Format](https://img.shields.io/pypi/format/xml2rfc)](https://pypi.org/project/xml2rfc/)
    
##### Generate RFCs and IETF drafts from document source in XML according to the IETF xml2rfc v2 and v3 vocabularies
    
</div>

- [Usage](#usage)
- [Docker](#docker)

---

### About xml2plaintext

This repository is a "twisted" variant of the original [xml2rfc project](https://github.com/ietf-tools/xml2rfc).

**xml2plaintext** is a lightweight variant of xml2rfc that converts RFC-style XML files into pure, unformatted plain text. It removes all non-content elements—such as headers, footers, page numbers, table of contents, references, and boilerplate—producing a clean text output ideal for downstream processing, diffing, and analysis. This tool is specifically designed for our project's workflow of processing Internet-Draft and RFC text content.

#### Features

- Strips headers, footers, and pagination
- No table of contents or references
- Outputs only the meaningful text content
- Fast, simple, and script-friendly

---

### Introduction

The [IETF] uses a specific format for the standards and other documents it publishes as [RFCs], and for the draft documents which are produced when developing documents for publications. **xml2rfc** takes as input an XML file that contains the text and meta-information about author names, and transforms it into suitably formatted output according to the IETF xml2rfc v2 and v3 vocabularies.

### Usage

**xml2rfc** accepts a single XML document as input and outputs to one or more conversion formats.

#### Example Usage

```sh
for FILE in folder_name/*.out.xml; do xml2rfc $FILE --v2 --raw --no-dtd; done
```

Run `xml2rfc --help` inside the Docker container for a full listing of command-line options.

### Docker

Run `./run.sh` command to build and start a Docker development environment. The initial build may take time because it downloads all required fonts as well.

```sh
./run.sh
```

[IETF]: https://www.ietf.org/
[RFCs]: https://www.rfc-editor.org/
[RFC7749]: https://www.rfc-editor.org/info/rfc7749
[RFC7991]: https://www.rfc-editor.org/info/rfc7991
[bis draft for 7991]: https://datatracker.ietf.org/doc/draft-iab-rfc7991bis/
[v3.rng]: xml2rfc/data/v3.rng
[documentation xml2rfc produces]: https://xml2rfc.tools.ietf.org/xml2rfc-doc.html
[preptool]: https://www.rfc-editor.org/info/rfc7998
[WeasyPrint]: https://weasyprint.org/
[WeasyPrint Docs]: https://doc.courtbouillon.org/weasyprint/stable/first_steps.html
