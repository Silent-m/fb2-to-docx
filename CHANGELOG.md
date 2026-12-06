# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## [0.1.0]

### Added
- Initial FB2 to DOCX converter (`fb2_to_docx.py`).
- Input from `.fb2` and `.fb2.zip` files, respecting the file's declared encoding.
- Book title and authors written to the document properties, plus an optional title page.
- Cover image support.
- Nested sections mapped to Heading 1–9.
- Inline formatting: bold, italic, strikethrough, superscript, subscript and code.
- Subtitles, epigraphs, citations, poems, stanzas, text authors and dates.
- Block images (scaled to fit the page width) and inline images.
- Tables, with bold header cells.
- Note references as superscript markers, and additional bodies such as notes after a page break.
