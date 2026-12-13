# Changes in this fork

This branch starts from Jarno Elovirta's DITA to Word plug-in
([jelovirt/com.elovirta.ooxml](https://github.com/jelovirt/com.elovirta.ooxml), Apache License 2.0) at
commit 7d1c615 on `master` (April 2023), because release 1.4.0 doesn't run on DITA-OT 4.4.2. The changes
were made for the Codex 2 DITA editor, which uses the plug-in for its Word output. Each is its own commit.

- **Notes:** a note whose first child isn't a paragraph (a list, or a hazard statement's message panel)
  had its content written twice, the second time inside a paragraph, which Word reports as unreadable.
  Now the label is a paragraph of its own, then the blocks (`docx/word/document.topic.xsl`).
- **Hazard statements:** the signal word, then the type of hazard, its consequence, and how to avoid it,
  as Note paragraphs rather than a bulleted list. The hazard symbol is left out
  (`docx/word/document.hazard-d.xsl`, new).
- **Language:** Word's default proofing language is the map's `xml:lang`, and the East Asian one too for
  Japanese, Chinese, and Korean (`docx/word/styles.xsl`, new, and its step in `build_template.xml`).
- **Pictures:** SVG becomes PNG with Batik, which the toolkit already carries for PDF
  (`org.dita.pdf2.fop`), instead of EMF with Inkscape, which had to be installed (`build_template.xml`,
  `docx/word/document.topic.xsl`, `docx/word/_rels/document.xml.xsl`, and `plugin.xml`). The
  `inkscape.exec` parameter is gone; `docx.svg2png.skip` skips the conversion.
- **Template** (`resources/Normal.docx`): no thumbnail picture and no "Template Title" in the header, and
  Word updates the fields when it opens the file, so the table of contents has page numbers.
