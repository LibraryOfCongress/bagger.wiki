# IARA's Accession Profile Use In Bagger

By [Tibaut Houzanme](mailto:thouzanme@iara.in.gov?subject=Re:%20IARA's%20Accession%20Profile%20Use%20in%20Bagger%20-%20SAA%20Blog) - Digital Archivist with the Indiana Archives and Records Administration & [John Scancella](mailto:jsca@loc.gov?subject=Re:%20IARA's%20Accession%20Profile%20Use%20in%20Bagger%20-%20SAA%20Blog) - Information Technology Specialist with the Library of Congress

_This quick report for the practitioner, drew from the "Bagger's Enhancements for Digital Accessions" (https://github.com/LibraryOfCongress/bagger/wiki/Bagger's-Enhancements-for-Digital-Accessions) post [in press] prepared for the Library of Congress’ blog (The Signal)._ 

### Context  

In the past, the Indiana Archives and Records Administration (IARA) would simply receive, hash and place digital accessions in storage, with the metadata keyed into a separate Microsoft Access Database. Currently, IARA is automating many of its records processes with the APPX-based Archival Enterprise Management system (AXAEM). When the implementation concludes, this open source, integrated records management and digital preservation system will become the main accessioning tool. For now, and for accessions outside AXAEM's reach, IARA uses Bagger.  Both AXAEM and Bagger comply with the BagIt packaging standard: accessions captured with Bagger can later be readily ingested by AXAEM. IARA anticipates time gains and record/metadata silos reduction.


### Initial Project Scope

IARA aims to capture required metadata for each accession in a consistent manner. Bagger allows this to be done through a standard profile. IARA developed a profile inspired by the fields and drop-down menus on its State Form ([SF48883](https://forms.in.gov/Download.aspx?id=7215)). When that profile was initially implemented, Bagger scrambled the metadata fields order and the accession was not easily understood. [John Scancella](mailto:jsca@loc.gov?subject=Re:%20Bagger's%20Enhancements%20for%20Digital%20Accessions%20-%20LOC%20Blog), the lead Bagger developer at the Library of Congress implemented a change that makes Bagger now keep the metadata sequence as originally intended in the profile. IARA then added additional metadata fields for preservation decisions.

### Scope Expansion and Metadata Fields

With  colleagues’ feedback, it appeared IARA's profile could be useful to other institutions. A generic version of the profile was then created, that uses more generic terms and made all the metadata fields optional. This way, each institution can decide which fields it would enforce the use of. This makes the generic profile useful to most digital records project and collecting institutions.

The two profiles display similar  metadata fields for context (provenance, records series), identity, integrity, physical, logical, inventory, administrative, digital originality, storage media or carriers types, appraisal and classification values, format openness and curation lifecycle information for each accession. Together with the hash values and files size that Bagger collects, this provides a framework to more effectively help evaluate, manage and preserve long term digital records. 

Below are the profile fields:

[Figure 1: IARA Profile with Sample Accession Screen (1 of 2)](https://cloud.githubusercontent.com/assets/879085/14188783/3b26f47c-f758-11e5-90f6-c403ca67f3ba.JPG)

![Figure 1: IARA Profile with Sample Accession Screen (1 of 2)](https://cloud.githubusercontent.com/assets/879085/14188783/3b26f47c-f758-11e5-90f6-c403ca67f3ba.JPG)



[Figure 2: IARA Profile with Sample Accession Screen (2 of 2)](https://cloud.githubusercontent.com/assets/879085/14188785/3b2bafbc-f758-11e5-9ee0-e001e286c337.JPG)

![Figure 2: IARA Profile with Sample Accession Screen (2 of 2)](https://cloud.githubusercontent.com/assets/879085/14188785/3b2bafbc-f758-11e5-9ee0-e001e286c337.JPG)



[Figure 3: Metadata Fields and Values in the bag-info.txt File after Bag Creation](https://cloud.githubusercontent.com/assets/879085/14188779/3b0e2f14-f758-11e5-8822-af19df0de7dc.JPG)

![Figure 3: Metadata Fields and Values in the bag-info.txt File after Bag Creation](https://cloud.githubusercontent.com/assets/879085/14188779/3b0e2f14-f758-11e5-8822-af19df0de7dc.JPG)

This test accession used random files accessible from the [Digital Corpora](http://digitalcorpora.org/corpora/govdocs) and [Open Preservation](http://openpreservation.org/technology/corpora/opf-format-corpus/) websites.

### Adopting or Adapting Profiles 

To use the [IARA's specific profile](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-IARA-Indiana-profile.json), its [generic version](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-Generic-profile.json) or any other profile in Bagger, download the [latest version](https://github.com/LibraryOfCongress/bagger/releases/latest) (as of this writing [2.5.0](https://github.com/LibraryOfCongress/bagger/releases/download/v2.5.0/bagger-2.5.0.zip)). To use a profile in Bagger, select the appropriate profile from the dropdown list when creating a new bag.  This will populate the screen with the required and optional metadata fields associated with the profile. 

For detailed instructions on how to edit the metadata fields, their required or optional obligation level, how to create a new profile, change an existing profile name to meet your project or institution’s requirements, please refer to the Bagger User Guide in the “doc” folder inside your downloaded Bagger.zip file.

Comments or suggestions on IARA’s profiles are welcome at <[erecords@iara.in.gov](mailto:erecords@iara.in.gov?subject=IARA's%20Digital%20Records%20Accession%20Profiles%20-%20Source:%20SAA%20Blog)>. To read the technical and background information on Bagger and these profiles, please refer to the [LOC's blog](https://blogs.loc.gov/digitalpreservation/). 