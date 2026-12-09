# ESPD-EDM 5.0.0-rc.1 Release Notes


**ESPD-EDM 5.0.0-rc.1 is a release candidate** for ESPD-EDM 5.0.0. It is published so that ESPD service providers and implementers can test ESPD-EDM 5.0.0-rc.1 before the final release. It is not the final release: [v4.1.0](https://github.com/OP-TED/ESPD-EDM/releases/tag/v4.1.0) remains the latest release.

The files in this release candidate carry version `5.0.0`, the version that the final release will have. Only this tag and this page mention `rc.1`.

## What is new in 5.0.0-rc.1

* Enterprise Architect (EA) model centred redesign: the criteria and code lists are generated from the EA conceptual model
* Data model migrated from Excel to JSON (`criterion/espd-edm.json`)
* Criterion code list replaced by the Exclusion Ground and Selection Criterion code lists
* Harmonisation with eCertis UUIDs
* `codelists/codelists.json`: a machine-readable index of all code lists, with their versions and sources;
* Upgrade to UBL 2.4 distribution files in `schemas/`
* Schematron and XSL validation files in `validation/`
* Enhanced models for Demo site
* GitHub issues fixed: #356, #386, #413, #423



### ESPD-EDM Criterion files - Data Structure 
- Created JSON schema to validate EA exports
- eCertis UUIDs harmonisation with ESPD-EDM
- Update to new version of Exclusion Ground (EG) and Selection Criterion (SC) code lists
- Uniformity of descriptions for QUESTION objects
- Merge SC "authorisation" (C27) and "membership" (C28) into "slc-suit-auth-mbrshp" (C66)
- Added EG "exg-mis-unrel-sec" (C67) 

### UBL 2.4
- UBL 2.4 distribution files updated. The folder schemas contains the official distribution files from OASIS - UBL Project
 
### Code lists
- Replaced Criterion code list with Exclusion Ground and Selection Criterion code lists
- The [codelists.json](https://github.com/OP-TED/ESPD-EDM/tree/v5.0.0/codelists/codelists.json) file provides a machine-readable reference of all code lists used by the ESPD-EDM, including their identifiers, versions, and the agency responsible for their maintenance

### Validation - Interoperability Testbed
- Update Schematron validation to align with code lists changes
- Update Schematron Business Rules for ESPD validation

### Online documentation
The documentation can be found on the [TED Documentation ESPD site](https://docs.ted.europa.eu/ESPD-EDM/latest/index.html) which will be updated as release candidates evolve to espd 5.0.0.
- Replaced diagram images with code-generated diagrams and updated their content
- Updated technical section
- Update business section
- The business rules page is generated automatically from the Schematron rules, so it always matches the rules used for validation

## Demo site
We have added the [ESPD Demo site](https://docs.ted.europa.eu/espd-demo/). A user interface (UI) to create, import and export ESPD Requests and Responses in version 5.0.0. The UI is generated from the ESPD-EDM models, so the users can see how the models work in practice.

## Using this release candidate

Download the source code below, or fetch individual files by tag, for example:

`https://raw.githubusercontent.com/OP-TED/ESPD-EDM/v5.0.0-rc.1/codelists/EOIDType.gc`

These addresses keep working while 5.0.0 is finalised.


Each repository is tagged `v5.0.0-rc.1` at that commit.

## Feedback

Please report problems found while testing through [GitHub issues](https://github.com/OP-TED/ESPD-EDM/issues/new/choose).


