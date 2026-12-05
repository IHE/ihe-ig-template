# IHE-template
This is the IHE template for the FHIR IG publisher -- ihe.fhir.template

This template should be used by all IHE profiles using the IG publisher
* Will select domain icon given the canonical URI
* Switch to no automatic header numbers using input/data/features.yml
  * `disable_autonumbering: true`

Details on the IG templating - http://build.fhir.org/ig/FHIR/ig-guidance/

## Trusted template

This template is based on [fhir2.base.template](https://github.com/HL7/ig-template-base2) and follows the
[rules for authors of trusted IG templates](https://github.com/HL7/ig-template-base2/blob/main/AUTHOR-RULES.md):

* It has no `scripts/` and no `config.json`: it runs nothing at build time, the base template does.
* Every value from the IG that the includes write into a page is escaped or checked: the canonical is only linked
  if it is http or https, and the domain logo is only shown if the domain has ASCII letters and digits only.
* The only script is `content/assets/js/google-analytics.js`, loaded by `src`, with the fixed IHE `G-` id. There are
  no inline scripts and no event handlers.
* Every change needs a pull request approved by one of the [code owners](.github/CODEOWNERS) (Grahame Grieve,
  Gino Canessa or David Otasek) and is checked with the [pull request checklist](.github/pull_request_template.md).

When this gets revised AND it is ready to be the latest formal template, then notify Grahame to make it real.  
> new version on https://fhir.org/templates, and that's the officially released version

