# IARA's Accession Profile Use In Bagger


_This quick report, geared towards the practitionner, has drawn from an earlier blog titled "Bagger's Enhancements for Digital Accessions" (https://github.com/LibraryOfCongress/bagger/wiki/Blog) prepared for the LOC's The Signal, and/or published on the CoSA/PERTTS portal._ 

## Context and Goals 

Making a Submission Information Packet (SIP) readily usable in, or ingestable by a preservation system helps with efficiency in the digital preservation workflow. This requires the preservation system's understanding of the SIP created.

In the past at IARA, digital records have been simply received, hashed and placed in networked storage, with the metadata entered in a separate Microsoft Access Database. IARA is going through a transformation of its records practices and has acquired an open source and integrated records management and digital preservation system --AXAEM. The APPX-based Archival Enterprise Management (AXAEM) is under implementation. When completed, it will be the main accessioning tool. Until then, and for accessions outside AXAEM's reach, IARA is using Bagger, because both tools comply with the BagIt standard and package, meaning accessions with Bagger can be readily ingested by AXAEM. This will save time, will eliminate work duplication and reduce the silos of records and metadata held in separate locations.

### Initial Project Scope, Technical Issues and Bagger Improvement

IARA's goal was to use a standard profile that enables the capture of required metadata for accessions in a consistent manner. IARA used the order, fields and drop-down menus on its traditional State Form ([SF 48883](https://forms.in.gov/Download.aspx?id=7215)) for accessions, to create its profile. Initially, Bagger sccrambled the order of these fields and the accession cannot be understood. Upon creating an issue ticket, John Scancella, the Bagger developper at the Library of Congress helped make a significant improvement to Bagger that now keeps the metadata sequence as originally intended in the profile. IARA then proceeded to create its profile, improved it to include additional metadata that would help more effectively deal with digital records preservation.

### Project Scope Expansion and Benefits for Processing

Through feedback from colleagues on its original profile, and upon this profile's inclusion in the enhanced version of Bagger, it appeared this profile could be useful for other institutions. The project's goal was then extended to use more generic terms for metadata fields than used at IARA, so they can be understood in most contexts. IARA also created a clone of its new accession profile to also include in Bagger. A key difference is that this generic version keeps all the metadata fields optional, so each institution using it can decide which fields to require value for. This makes the generic profile particularly usable and by most digital records accessioners or collecting institutions.

The generic or IARA's profile contain key context (provenance, series), identity, integrity, physical, logical, inventory and administrative, digital originality, values representing storage media or carriers types that helped with records transfer, appraisal and classification values, format openness, and curation lifecycle information on each digital accession. Coupled with additional metadata that Bagger helps collect such as hash value and size, inventory values for media and all the metadata help describe digital records in a way that metadata fields that are useful for making decisions about them now or later. Plus each accession will have most of the description to help understand it and validate its integrity over time.  

### Use Existing Profiles or create your Own

To use the IARA's profile, its generic version or any other profile, just download the newest Bagger version. 
To enforce metadata fields collection, change "Required: false" to "Required: true" in the local Json profile in the Bagger folder. Also, one can add to, substract from, or modify the profile fields names and drop-down values to meet any metadata collection requirement.  