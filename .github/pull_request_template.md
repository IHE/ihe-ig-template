Thanks for providing the PR!

Please note that this is a trusted template. Template trusted is the same as us trusting you to inject code into content at
build.fhir.org, and to run code during the ci-build process. For this PR and review ensure that no rogue code makes it's way into the template.

Every change is reviewed against the [rules for authors of trusted IG templates](https://github.com/HL7/ig-template-base2/blob/main/AUTHOR-RULES.md)
by another person and by AI before it's released (rule 23). In particular:

- [ ] Scripts, stylesheets (`.xslt`), jars and the data files they read are in `scripts/` and registered in `config.json` (rules 1-4)
- [ ] Nothing from the IG or from a file outside `scripts/` reaches a command, file path, URL or `eval` (rules 5-11, 22)
- [ ] Every value from the IG or from `_data` written into a page is escaped (`| escape`, `| escape_once`, `| url_encode`), IG-supplied links are only used when they are `http`, `https`, `mailto` or relative, and no value is pasted into script text (rule 14)
- [ ] No inline `<script>`; scripts are `.js` files in `content/` (rules 15, 16)
- [ ] Event handlers only call functions defined in the template's `.js` files; no `javascript:` URLs (rules 18, 19)
- [ ] Scripts never build HTML from IG data (`innerHTML`, `.html()`), and `markdownify` is only used for page output, never for data a script reads (rules 14, 20, 21)

See https://chat.fhir.org/#narrow/stream/179252-IG-creation/topic/Trusted.20Template.20Process for additional information.
