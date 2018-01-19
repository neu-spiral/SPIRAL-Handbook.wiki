# Writing Papers

* [Basic Paper Writing and Formatting Advice](#basic-paper-writing-and-formatting-advice)
* [First Author Checklist for All Written Products](#first-author-checklist-for-all-written-products)
* [Product Package](#product-package)
* [Package Naming Conventions](#package-naming-conventions)
* [Archiving Packages](#archiving-packages)
* [Acknowledgment Text](#acknowledgment-text)
* [Additional Notes](#additional-notes)


You will be doing a lot of this while a SPIRAL member, so make sure to familiarize yourself with the following rules, conventions, and tips. In the text below, `S` refers to the [S Drive](computing-resources#s-drive) and `G` refers to the [Google Drive](computing-resources#google-drive). Instead of `CSL`, use your group's respective directory instead.


## Basic Paper Writing and Formatting Advice

* Read `S:\CSL\_Resources\ScholarlyWriting`
* Use [LaTeX](additional-resources#latex--writing)
* Have something interesting to say; say it; stop.
* Use consistent and rigorous notation in equations. Use a crisp language.
* Do not ever use default Matlab figure settings for lines and fonts.
* Always put (physically) meaningful axis labels and descriptive titles on figures.
* CSL presentations/posters must use these templates: `S:\CSL\_Resources\Templates`

## First Author Checklist for All Written Products

* Initiate and share a ShareLatex project using the CSL account! Substitute `DOCX` or `GDOC` if necessary.
* Initiate a product package in `S:\CSL\WorkingOn`
* Include acknowledgements to specific grants (below). Confirm with your advisor and other coauthors.
* Move the complete package to `S:\CSL\Submitted` by the time of submission. Submit with approval of coauthors.
* Email submitted version to coauthors (ShareLatexZIP + PDF) immediately after submission.
* Provide timely updates to coauthors about all status changes; update package in `S:\CSL`.

## Product Package

All code and data will be made available on the internet. Our goal is reproducible research. *Start preparing the package during the coding/writing process!* In `S:\CSL\WorkingOn` create a directory that includes these subfolders (see naming convention below for package/project names):


* `\code` contains all software (with `\documentation`).
* `\data` contains all data (with descriptive text and nicely organized for ease of use).*
* `\figsource` contains sources of figures/images in a quality/editable format (e.g. `*.fig`, `*.png`, `*eps`).
* `\misc` contains other relevant items such as internal notes, relevant media files, etc.
* `\paper` contains Latex/Word sources. ZIP containing the Sharelatex project is acceptable.
* `\presentation` contains all presentation/poster materials.
* **PDF** file of the latest version of the paper.

> **Tip.** If code/data for package are identical to existing package coded with S or DT, may put a `readme.txt` pointing to source.

## Package Naming Conventions

Each product must have a unique identifier according to the following convention: 

    X_Author_Title_Venue_Year

This applies to packages in `S`, ShareLatex projects, folders in `G`, etc…	
Here: 
* **Author =** Family name of first author
* **Title =** A short descriptive title
* **Venue =** Conference/journal/book/University acronym
* **Year =** Publication year
* **X =** Indicator for type of document from the following table:

| | | | |
|----------------------|---------------------------|------------------------|------------------|
|**A =** Abstract      | **DT =** archive-worthy DaTa  | **N =** discussion/lab Notes| **T = M.Sc.** Thesis|
|**B =** Book              | **G =** Grant proposal        | **P =** Presentation or Poster | **TR =** Technical Report |
|**BC =** Book Chapter     | **ID =** Invention Disclosure | **PR =** PRoposal | **O =** Other product type(s) |
|**C =** Conference paper  | **J =** Journal paper         | **PT =** PaTent | |
|**D =** Ph.D. Dissertation  | **M =** Media files           | **S =** Software | |
 

## Archiving Packages
 
The first author is responsible for updating package folders in `S/CSL` and moving them through `/WorkingOn` to `/Submitted` to other appropriate folders as status changes occur. Each package in `S/CSL` follows this trajectory in time:

* Initiate in `\WorkingOn` (use `_venueTBD_yearTBD` if these parts are unknown at the time)
* When submitted move to `\Submitted` (now _venue should be known; leave `_yearTBD` if this is still uncertain)
  * If accepted, leave in `\Submitted` but prepend `___Accepted___` to the folder name (temporary indicator) 
  * If rejected move to `\Year\Rejected`
* When published move to appropriate subfolder `\Year` (and insert `_year` value as appropriate in package name)

Data acquired for projects (from experiments we conduct or from collaborators) must be archived as a product coded with DT, including descriptive documentation (paper, code for acquisition etc, as appropriate). Other product packages that make use of a raw DT package, need not copy the raw data files into their data subfolders, however they should include any processed data generated in process under their data folder, citing the raw DT package as the source as appropriate. This will: 
1) achieve archival raw data organization to enable reproducible research and data reusability, 
2) avoid duplicate copies of raw data.

## Acknowledgment Text 

Please use the following generic acknowledgement sentences as appropriate for your particular product. Most of the time, these should be sufficient, but just to make sure, the first author should confirm with all coauthors. Others may want to acknowledge additional grants.

* **ASSIST/iROP**

> Our work is supported by NIH (R01EY019474, P30EY10572), NSF (SCH-1622542 at MGH; SCH-1622536 at Northeastern; 
> SCH-1622679 at OHSU), and by unrestricted departmental funding from Research to Prevent Blindness (OHSU).

* **Brain-interfaces** (possibly including some SHARP papers)

> Our work is supported by NSF (IIS-1149570, CNS-1544895), NIDLRR (90RE5017-02-01), and NIH (R01DC009834). 
> Relevant code and data will be disseminated via Northeastern University Digital Repository Service, in 
> collection NEU/COE/ECE/CSL (permalink: http://hdl.handle.net/2047/D20199232).

* **Retina** (on a case by case basis, we may cite other grants, please ask Deniz)

> Our work is supported by NSF (SCH-1622536) and NIH (R01EY019474). Relevant code and data will be disseminated  via Northeastern University Digital Repository Service, in collection NEU/COE/ECE/CSL (permalink: http://hdl.handle.net/2047/D20199232).

* **SHARP** (on a case by case basis, we may cite other grants, please ask Deniz)

> Our work is supported by IARPA (2014-13121700007). Relevant code and data will be disseminated via Northeastern University Digital Repository Service, in collection NEU/COE/ECE/CSL (permalink: http://hdl.handle.net/2047/D20199232).

* **Protein** (on a case by case basis, we may cite other grants, please ask Deniz)

> Our work is supported by NSF (MSB-1158340). Relevant code and data will be disseminated via Northeastern University Digital Repository Service, in collection NEU/COE/ECE/CSL (permalink: http://hdl.handle.net/2047/D20199232).

* **LabError** (on a case by case basis, we may cite other grants, please ask Deniz)

> Our work is supported by NSF (IIS-1118061, IIS-1149570). Relevant code and data will be disseminated via Northeastern University Digital Repository Service, in collection NEU/COE/ECE/CSL (permalink: http://hdl.handle.net/2047/D20199232).

* **NICE** 

> We would like to acknowledge support for this project from the NSF grant IIS-1546428.

* **RCM**

> This project was supported by NIH grant R01CA199673 from NCI. This project was also supported in part by MSKCC's Cancer Center core support NIH grant P30CA008748 from NCI.

Additional sentence if Todd Leen is co-author: 

> Todd Leen was supported by NSF grant IIS-1258633.” Todd’s affiliation is Georgetown University.

## Additional Notes

Please ask coauthors how they like their name spelled.

Deniz prefers:

> Deniz Erdoğmuş -- in Latex, `Deniz Erdo\u{g}mu\c{s}` 

Please use the following affiliation and emails with appropriate usernames for CSL coauthors:
		
> Cognitive Systems Laboratory, ECE Department, Northeastern University, Boston, MA, USA
> `{username1, username, erdogmus}@ece.neu.edu`


