### How to convert GitHub markdown to a document

Use Pandoc utility, available at [Installing](http://pandoc.org/installing.html)

Example command line to convert SBE spec sections to a Word document:

`pandoc -f gfm -t docx -o SBE-RC4.docx --reference-doc=SBE-RC3.docx 00Title.md 00Contents.md 01Introduction.md 02FieldEncoding.md 03MessageStructure.md 04MessageSchema.md 05SchemaExtensionMechanism.md 06UsageGuidelines.md 07Examples.md 08ReleaseNotes.md`