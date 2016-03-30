# IARA's Accession Profile Use In Bagger

By [Tibaut Houzanme](mailto:thouzanme@iara.in.gov?subject=Re:%20IARA's%20Accession%20Profile%20Use%20in%20Bagger%20-%20SAA%20Blog) - Digital Archivist with the Indiana Archives and Records Administration & [John Scancella](mailto:jsca@loc.gov?subject=Re:%20IARA's%20Accession%20Profile%20Use%20in%20Bagger%20-%20SAA%20Blog) - Information Technology Specialist with the Library of Congress

_This quick report, geared towards the practitioner, has drawn from a post titled "Bagger's Enhancements for Digital Accessions"[in press] (https://github.com/LibraryOfCongress/bagger/wiki/Bagger's-Enhancements-for-Digital-Accessions) prepared for the Library of Congress’ blog (The Signal)._ 

### Context  

In the past at the Indiana Archives and Records Administration’s (IARA) digital records have simply been received, hashed and placed in networked storage, with the metadata keyed into a separate Microsoft Access Database. Currently IARA is going through a transformation of its records practices and has acquired an open source and integrated records management and digital preservation system --AXAEM. When completed, this APPX-based Archival Enterprise Management (AXAEM) system will be the main accessioning tool. Until then, and for accessions outside AXAEM's reach, IARA uses Bagger.  Both AXAEM and Bagger comply with the BagIt packaging standard, meaning accessions captured with Bagger can later be readily ingested by AXAEM. This will save time, eliminate work duplication and reduce the silos of records and metadata held in separate locations.

### Initial Project Scope

IARA's goal is to capture required metadata for each accession in a consistent manner.  Bagger allows this to be done by using a standard profile. IARA developed a profile specific for its use, inspired by the fields and drop-down menus on the traditional State Form ([SF48883](https://forms.in.gov/Download.aspx?id=7215)) for accessions. When initially implemented, Bagger scrambled the order of these fields and the accession was not easily understood. [John Scancella](mailto:jsca@loc.gov?subject=Re:%20Bagger's%20Enhancements%20for%20Digital%20Accessions%20-%20LOC%20Blog), the lead Bagger developer at the Library of Congress implemented a change that makes Bagger now keep the metadata sequence as originally intended in the profile. IARA then added additional metadata fields to more effectively manage the long-term preservation of digital records.

### Scope Expansion and Benefits

Through feedback from colleagues, it appeared IARA's profile could be useful to other institutions. A generic version of IARA’s profile was also created using more generic terms, and with all the metadata fields being optional, so each user can decide which fields they would like to use. This makes the generic profile useful to most digital records accessioners or collecting institutions.

The new profiles contain fields for key information on the context (provenance, records series), identity, integrity, physical, logical, inventory, administrative, digital originality, storage media or carriers’ types, appraisal and classification values, format openness, and curation lifecycle information for each digital accession. This, along with the metadata that Bagger collects such as hash values and files size, provide a framework to help manage and make decisions about preserving accessioned records now or in the future. 

### Adopting or Adapting Profiles 

To use the [IARA's specific profile](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-IARA-Indiana-profile.json), its [generic version](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-Generic-profile.json) or any other profile in Bagger, download the [latest version](https://github.com/LibraryOfCongress/bagger/releases/latest) (as of this writing [2.5.0](https://github.com/LibraryOfCongress/bagger/releases/download/v2.5.0/bagger-2.5.0.zip)). To use a profile in Bagger, select the appropriate profile from the dropdown list when creating a new bag.  This will populate the screen with the required and optional metadata fields associated with the profile. 

For detailed instructions on how to edit the metadata fields, their required or optional obligation level, how to create a new profile, change an existing profile name to meet your project or institution’s requirements, please refer to the Bagger User Guide in the “doc” folder inside your downloaded Bagger.zip file.

Comments or suggestions on IARA’s profiles are welcome at <[erecords@iara.in.gov](mailto:erecords@iara.in.gov?subject=IARA's%20Digital%20Records%20Accession%20Profiles%20-%20Source:%20SAA%20Blog)>. To read the technical and background information on Bagger and these profiles, please refer to the [LOC's blog](https://blogs.loc.gov/digitalpreservation/). 