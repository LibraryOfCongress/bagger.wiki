_By [John Scancella](mailto:jsca@loc.gov?subject=Re:%20Bagger%27s%20Enhancements%20for%20Digital%20Accessions%20-%20LOC%20Blog) - Information Technology Specialist with the Library of Congress & [Tibaut Houzanme](mailto:thouzanme@iara.in.gov?subject=Re:%20Bagger%27s%20Enhancements%20for%20Digital%20Accessions%20-%20LOC%20Blog) - Digital Archivist with the Indiana Archives and Records Administration. This original version has been edited and published on the LOC’s Signal blog at [http://blogs.loc.gov/digitalpreservation/2016/04/baggers-enhancements-for-digital-accessions/?loclr=eadpb](http://blogs.loc.gov/digitalpreservation/2016/04/baggers-enhancements-for-digital-accessions/?loclr=eadpb)_


## What is Bagger?
Bagger is a digital records packaging and validation tool based on the [BagIt Specification](http://tools.ietf.org/html/draft-kunze-bagit). This BagIt-compliant software allows creators and recipients of BagIt packages to verify that the files in the bag are complete and valid. This is done by creating manifests of which files should exist in the bag, and their corresponding checksum. Built on Java, Bagger works in a wide variety of computing environments such as Windows, Linux, and Mac. And as a Graphic User Interface (GUI) application, Bagger is a simpler tool for the average computer user than the Command-Line Interface (CLI) implementation of BagIt.


## Recent Technical Improvements and Benefits
Many improvements were made to Bagger recently:
* Adding more profiles to Bagger gives the user and archival communities more options. Users can select from various existing profiles and fields as they  decide on their own requirements.
* Bagger’s build system was switched to Gradle. Gradle is quickly becoming the standard build system for Java applications, and its use contributes to future proofing Bagger's improvements by giving Bagger the advantage of having a domain specific language (DSL) that leads to concise, maintainable, and comprehensible builds. 
* The lowest compatible version of Java that Bagger can run with is now 1.7. Running Bagger with at least Java 1.7 helps with security, and brings a whole host of new programming language features that allow for easier maintenance and performance improvement. 
* General code cleanup was performed for easier maintenance.
* Long standing bugs/issues were fixed.


## IARA's Digital Records Accession Profile
The Indiana Archives and Records Administration (IARA) prepared a relatively detailed accession profile that is included with Bagger version [2.5.0](https://github.com/LibraryOfCongress/bagger/releases/download/v2.5.0/bagger-2.5.0.zip) [(Digital-Records-Accession-IARA-Indiana-profile.json)](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-IARA-Indiana-profile.json) . A generic version of this profile is also supplied, where metadata fields are all optional [(Digital-Records-Accession-Generic-profile.json)](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-Generic-profile.json). These profiles were designed to help facilitate the accessioning of digital records, with preservation actions and management in mind. Overall, intellectual and physical components of digital records' metadata were targeted. The justifications behind the included metadata fields in these new profiles are four folds:

1. **Consistent metadata fields with simple descriptors**. The metadata field names use generally clear and simple terms that can be understood. The consistency in the order of the fields on the display screen and in the metadata text file (part of the recent improvements) is also a benefit to data entry and review. The profiles use pre-identified values in drop-down menus that will help reduce typing mistakes and enforce cleaner metadata collection. The Indiana profile also uses pre-populated field entries such as names and addresses, which help reduce repetitive data entry and save time during accessioning.

2. **Adaptable to various institutional contexts and practices**. IARA requires the collection of metadata it deems essential for digital records, and these are represented in its profile. To make the profile adaptable across institutions, the generic version uses optional fields only. Individual users can edit the metadata fields, delete them or change their optional/required status. Switching between "Required: false" to "Required: true" in the local Json file will be sufficient to help achieve the desired level of enforcement appropriate for each institution. Additional fields from the main menu can be added that draw from the BagIt specification. Also, custom metadata fields can be created or added on the fly, if needed.

3. **Collection of data points that matter for preservation decisions and actions**. Some of the metadata fields added to standard accession fields help to identify records that are available only in digital formats so they can be treated accordingly; others assist with being able to locate records in proprietary digital formats that need migration to open standards formats. Information about sensitive records can also be captured to assist with prioritization and access management. 

4. **Make automation possible through fields mapping**. By using a consistent and orderly metadata fields in a profile, bags will be created with well structured and predictable metadata sequence and value. This makes it easier to map the bag’s fields, values, or collected information to a preservation system's database fields. Investing in this automation opportunity will likely reduce the data entry time when importing bags into a preservation system. This assumes that the preservation system is either BagIt-compliant already (interoperability benefit), or will be made to effectively know what to do with each part of the bags, each metadata field and the captured values (to be achieved through integration). Following are two screenshots of Bagger with the full list of metadata fields for a sample accession:



[Figure 1: IARA Profile with Sample Accession Screen 1 of 2)](http://blogs.loc.gov/digitalpreservation/files/2016/04/bagger1.jpg)
![illustration](https://github.com/houzanme1/bagger/blob/master/Bagger_Digital-Records-Accession-IARA-INDIANA-profile_screen-1of2.PNG)




[Figure 2: IARA Profile with Sample Accession Screen 2 of 2)](http://blogs.loc.gov/digitalpreservation/files/2016/04/bagger1.jpg)
![illustration](https://github.com/houzanme1/bagger/blob/master/Bagger_Digital-Records-Accession-IARA-INDIANA-profile_screen-2of2.PNG)


In both screenshots, the letter "R" next to a metadata field means that a value, or the right value must be entered or selected before the bag can be finalized. The drop-down selection marked with "???" indicates, a value can be selected through clicks. Also question marks “???” as a value, or a different value in their place can be used as placeholder that may be found and replaced later with the correct value, if necessary. In IARA’s experience, a single accession may come on multiple storage media/carriers. For that reason, the “records/Medium carrier” field has been repeated five times (arbitrarily) to allow for multiple choices and entries, and can be further expanded. The number of media received, when entered with consistency, can help with easier media count and inventories. Once completed, Bagger also adds, in the bag-info.txt metadata file, the size of the bag in Bytes and in Megabytes. When all the required metadata are entered, and the files added, the bag can be completed. A successful bagging session process will see this message displayed: "Bag Saved Successfully".

The fictitious metadata values in the first two figures above are for demonstration and include additional metadata such as hash value and file size in the figure  below:

[Figure 3: Figure 3: Metadata Fields and Values in the bag-info.txt File after Bag Creation)](https://cloud.githubusercontent.com/assets/879085/14188779/3b0e2f14-f758-11e5-8822-af19df0de7dc.JPG)
![illustration](https://cloud.githubusercontent.com/assets/879085/14188779/3b0e2f14-f758-11e5-8822-af19df0de7dc.JPG)

This test accession used random files freely accessible from the [Digital Corpora](http://digitalcorpora.org/corpora/govdocs) and [Open Preservation](http://openpreservation.org/technology/corpora/opf-format-corpus/) websites.

## Adopting or Adapting Profiles 

IARA's accession profile, the generic version or any profile available in Bagger can be used as is, if it meets the user's requirements. Or they can be customized to fit institutional needs such as enforcing certain metadata, field name modification, additional fields or drop-down values, and to support other document forms (e.g. audiovisual metadata fields such as linear duration of content). As Bagger's metadata remain extensible, a profile can be created to fit almost any project. And the more profiles are available directly in Bagger, the better for the archival community who will have choices. 

To use the [IARA's profile](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-IARA-Indiana-profile.json), its [generic version](https://github.com/LibraryOfCongress/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-Generic-profile.json) or any other profile in Bagger, download the [latest version (as of this writing 2.5.0)](https://github.com/LibraryOfCongress/bagger/releases/latest). To start an accession, select the appropriate profile from the drop-down list. This will populate the screen with profile-specific metadata fields. Select files or folders, enter values, and save the bag.

For detailed instructions on how to edit metadata fields and their obligation level, create a new profile, or change an existing profile to meet the project/institution’s requirements, please refer to the Bagger User Guide in the “doc” folder inside the downloaded Bagger.zip file.

## Additional Notes on BagIt and Bagger

The Bagger application, created for the U.S. Library of Congress as a digital records packaging and ingesting tool, is based on the [BagIt Specification, Draft 13, version 0.97](http://tools.ietf.org/html/draft-kunze-bagit-13). BagIt is a "hierarchical file packaging format designed to support disk-based or network-based storage and transfer of arbitrary digital content". According to the specification, a bag consists of a payload (digital files) and tags (metadata) "intended to facilitate and document the storage and transfer of the bag”. The name BagIt is inspired by the "enclose and deposit" method (ENCDEP), sometimes referred to as "bag it and tag it". Further, the specs indicate that "BagIt is widely used for preserving digital assets originating from different domains". BagIt has been adopted for digital preservation by The Library of Congress, the Dryad Data Repository, the National Science Foundation DataONE, the Rockefeller Archive Center. BagIt is also used at these universities: Cornell, Purdue, Stanford, Ghent, New York and the University of California. BagIt has been implemented in Python, Ruby, Java, Perl, PHP, and in other programming languages.

## How to Download and Use Bagger's Latest Version

Download Bagger’s [latest version (2.5.0 as of this writing)](https://github.com/LibraryOfCongress/bagger/releases/latest). Future releases can be downloaded from the Library of Congress’ GitHub repository (https://github.com/LibraryOfCongress/bagger/releases/latest). This repository can also be watched (subscribed to), so that new releases can be automatically shared. For basic instructions on how to use Bagger please see the userguide in the Bagger download, in the doc folder.


## Feedback and How to Contribute

Feedbacks are encouraged and below are some recommended ways to provide them and contribute:
* The Digital Curation Google Group (https://groups.google.com/d/forum/digital-curation) is an open discussion list that reaches many of the contributors to, and users of this open-source project.
* Comments or suggestions on IARA’s profiles are welcome at erecords@iara.in.gov.
* For any issues, please open a GitHub ticket.
* To contact a developer at The Library of Congress please email repo-dev@listserv.loc.gov.
* To contribute to the code, please see our Contributing notice and submit a pull request.


## Credits
* The generic profile has benefited greatly from the overall framework developed by the InterPARES Trust's prior studies on authenticity and metadata profile in applications. Our sincere thanks to Prof. Luciana Duranti, Corinne Rogers, Joseph T. Tennis (UW), Lyse Rowledge, Kat Timms (LAC), Scott Owens, and the InterPARES Trust Team for the permission to use part of their content, additional resources and useful comments they shared. Their contribution is primarily of conceptual nature.
* The following colleagues helped improve the profiles from practitioner’s perspective: Carol Kussmann (Digital Preservation Analyst at the University of Minnesota Libraries), Sarah Barsness (Digital Collections Assistant, Minnesota Historical Society), and Nick Connizzo (Digital Archivist, Vermont State Archives).

## Resources

**Application Profile for Authenticity Metadata**

InterPARES Trust, Rogers, C., Tennis, J. (February 2012). InterPARES 3 Project: General Study 15 – Application Profile for Authenticity Metadata. Retrieved from http://interpares.org/mwg-internal/de5fs23hu73ds/progress?id=5WuA3LglBa6E2jBjoatNGo_6s8wTPsCABc-lo2Nl9q4,&dl. Accessed 3/9/16

**Topics in Digital Preservation & Accession Metadata**

* InterPARES Trust, ICA. (July 2012). Digital Records Pathways: Topics in Digital Preservation: Module 5: From ad hoc to Governed Appraisal Strategies for Gaining Control of Records in Network Drives. Retrieved from http://interpares.org/ip3/display_file.cfm?doc=ip3_canada_gs12_module_5_july-2012_DRAFT.pdf. Accessed 3/15/2016. NB: Some of the wordings in this resource were used with permission in the Json profile and drop-down menu.
* Sarah Barsness et. al. Outline of Elements for an Electronic Records Transfer Form. Retrieved from : https://docs.google.com/document/d/1BhgETgtYYJmpHgvPpHn2uvBm0ogNRF6rXTbBAU0mDdQ/edit?usp=sharing 
* All Digital Objects are Born Digital Objects
Owens, T. (May 15, 2012). All Digital Objects are Born Digital Objects. Retrieved from http://blogs.loc.gov/digitalpreservation/2012/05/all-digital-objects-are-born-digital-objects/. Accessed 3/1/16

**Packaging Content with Bagger**

United States Copyright Office (04/12/2012). Packaging Content with Bagger: BaggerForCAD instructions_v4. Retrieved from http://tinyurl.com/z4np5bn. Accessed 2/25/16

**Electronic Records Inventory**

Houzanme, T., Grimm, S. (June 10, 2014). Electronic Records Inventory: A CoSA Educational Webinar. Retrieved from https://www.statearchivists.org/files/8114/5140/8947/2014-06_SERIWebinarSlides_ERInventory.pdf. Accessed 2/28/16

**Bagit Specification**
IETF, Kunze et al. (January 2016). BagIt Specification Version 0.97, Draft 13. Retrieved from http://tools.ietf.org/html/draft-kunze-bagit-13. Accessed 3/11/16   
       
**Bagger User Guide**
LOC. Bagger User Guide (also supplied with Bagger). Retrieved from https://github.com/LibraryOfCongress/bagger/raw/master/bagger/doc/BaggerUserGuide.doc Accessed 4/8/16                                         