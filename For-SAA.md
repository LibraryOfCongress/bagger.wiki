# IARA's Accession Profile Use In Bagger


_This report has drawn from an earlier blog titled "Bagger's Enhancements for Digital Accessions" (https://github.com/LibraryOfCongress/bagger/wiki/Blog) prepared for the LOC's The Signal, and/or published in different sources. This SAA version is geared towards the practitioner and provides more background for the use of Bagger at the Indiana Archives and Records Administration (IARA)._ 

## Context and Goals 

Making the output of a digital records accession or Submission Information Packet (SIP) creation tool readily usable in a preservation system helps achieve an efficient digital preservation workflow. One such benefit is realized with the preservation system understanding of, and ingesting of the SIP created.

In the past, digital records have been accepted as is, hashed and placed in networked storage, with the metadata entered in a separate Microsoft Access Database. IARA is going through a transformation of its records practices and has acquired an open source and integrated records management and digital preservation system --AXAEM. The APPX-based Archival Enterprise Management (AXAEM) is under implementation. When completed, it will be the main accession tool. Until then, or for accessions outside AXAEM's reach, IARA is using Bagger. 

AXAEM complies with the BagIt standard and package. Hence, IARA's choice and use of Bagger is aided by the fact its accessions with Bagger can be readily ingested by AXAEM. This will save time, will eliminate work duplication and reduce the silos of records and metadata held in separate locations.

### Initial Project, Technical Issues and Bagger Improvement

Aware of the benefits of usng Bagger, IARA's goal was to use a standard profile that enables the capture of required metadata for accessions in a consistent manner. When used the order, fields and drop-down menus on its traditional accession State Form ([SF 48883](https://forms.in.gov/Download.aspx?id=7215)) to create its profile , IARA noticed that Bagger sccrambled the order of these fields and the accession cannot be understood. Upon creating a ticket, John Scancella, the Bagger developper at the Library of Congress helped improve Bagger to keep the sequence as originally intended in the profile. IARA then proceeded to create its profile, improved it to include additional metadata that would help more effectively deal with digital records preservation.

### Project Scope expansion and benefits for Processing

Upon feedback from colleagues on the original profile, and the inclusion of if in the improved version of Bagger, it appeared it could be useful for other institutions. The project's goal was then extended to use more generic terms for metadata fields that can be understood in most contexts. IARA also created a clone of its new accession profile to also include in Bagger. This generic version does has all fields optional, so each institution can decide which fields to require value for. 

The generic or IARA's profile contain key context, identity, integrity, physical, logical, inventory and administrative information fields for accession. Values representing storage types, media or carriers that helped with records transfer, Appraisal and classification values can be selected. Coupled with additional metadata that Bagger helps collect such as hash value and size, inventory values for media and all the metadata help describe digital records in a way that metadata fields that are useful for making decisions about them now or later. Plus each accession will have most of the description to help understand it and validate its integrity over time.  

### Use Existing Profiles or create your Own

To use the IARA's profile, its generic version or any other profile, just download the newest Bagger version. 
To enforce metadata fields collection, change "Required: false" to "Required: true" in the local Json profile in the Bagger folder. Also, one can add to, substract from, or modify the profile fields names and drop-down values to meet any metadata collection requirement.  