![John Scancella. Photo by Mike Ashenfelder. Source: http://blogs.loc.gov/digitalpreservation/2016/04/baggers-enhancements-for-digital-accessions/?loclr=eadpb](http://blogs.loc.gov/digitalpreservation/files/2016/04/john_03-232x300.jpg)
_By [John Scancella](mailto:jsca@loc.gov?subject=Re:%20Bagger%27s%20Enhancements%20for%20Digital%20Accessions%20-%20LOC%20Blog) - Information Technology Specialist with the Library of Congress & [Tibaut Houzanme](mailto:thouzanme@iara.in.gov?subject=Re:%20Bagger%27s%20Enhancements%20for%20Digital%20Accessions%20-%20LOC%20Blog) - Digital Archivist with the Indiana Archives and Records Administration. This original version has been edited and published on the LOC’s Signal blog at [http://blogs.loc.gov/digitalpreservation/2016/04/baggers-enhancements-for-digital-accessions/?loclr=eadpb](http://blogs.loc.gov/digitalpreservation/2016/04/baggers-enhancements-for-digital-accessions/?loclr=eadpb)_


## What is Bagger?
Bagger is a digital records packaging and validation tool based on the [BagIt Specification](http://tools.ietf.org/html/draft-kunze-bagit). This BagIt-compliant software allows creators and recipients of BagIt packages to verify that the files in the bag are complete and valid. This is done by creating manifests of which files should exist in the bag, and their corresponding checksum. Built on Java, Bagger works in a wide variety of computing environments such as Windows, Linux, and Mac. And as a Graphic User Interface (GUI) application, Bagger is a simpler tool for the average computer user than the Command-Line Interface (CLI) implementation of BagIt.


## Recent Technical Improvements and Benefits
Many improvements have been made to Bagger in 2016. Chief among them are the ability to order metadata sequence (bag-info fields) in custom profiles and to achieve consistency in display and data entry. New profiles have been added, the build system was switched to Gradle, and the Java requirement upgraded to 1.7 and later. Here are the some of the benefits of these improvements:
* Adding more profiles to Bagger's versions going forward would give the user and archival communities more options. Also, users can compare various existing profiles and fields to decide on their own requirements.
* Gradle, as the build system gives Bagger the advantage of having a domain specific language (DSL) that leads to concise, maintainable and comprehensible builds or versions.
* Compiling Bagger with at least Java 1.7 not only helps with security, but more importantly brings a [whole host of new  programming language features](https://www.oreilly.com/learning/java7-features) that allow for easier maintenance and performance improvement.
In addition to these changes, Bagger went through a general code cleanup and long standing bugs/issues were closed. This leaves us to address the new profiles created and their benefits.

## IARA's Digital Records Accession Profile
The Indiana Archives and Records Administration prepared a relatively detailed accession profile that is included with the newest version of Bagger ([Digital-Records-Accession-IARA-Indiana-profile.json](https://github.com/houzanme1/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-IARA-Indiana-profile.json)). A generic version of it was also included, which metadata fields are all optional ([Digital-Records-Accession-Generic-profile.json](https://github.com/houzanme1/bagger/blob/master/bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/Digital-Records-Accession-Generic-profile.json)). These profiles were designed to help facilitate accessions or bagging of digital records, with preservation actions and management in mind. Overall, intellectual and physical components of digital records' metadata were targeted. [Specifically, context, identity, integrity, physical, logical, inventory and administrative information are sought.](#application-profile-for-authenticity-metadata) The justifications behind these profiles are four folds: 

1. **Consistent metadata fields with simple descriptors**. The metadata fields names use generally clear and simple terms that can be understood. The consistency in the order of the fields on the display screen and in the metadata text file (recent improvements) is also a benefit to data entry. The pre-identified values for the drop-down menus will help reduce typing mistakes and enforce cleaner metadata collection. Pre-populated fields entries such as names and addresses will help reduce repetitive tasks and save time during accessions.

2. **Adaptable to various institutional contexts and practices**. IARA requires the collection of metadata it deems essential for digital records. The generic profile only has optional fields. Optional fields may be eliminated from a session screen, if not needed. Switching between "Required: false" to "Required: true" in the local Json file will be sufficient to help achieve the desired level of enforcement appropriate for each institution. Additional fields from the main menu can be added, that draw from the BagIt specification. Also, custom metadata fields can be created or added on the fly, if needed.

3. **Collection of data points that matter for preservation decisions/actions**. For example, some of the reasons for collecting metadata values for preservation decisions and actions include the possibility to identify records that are available only in digital formats in order to treat them accordingly; being able to locate records in proprietary digital formats that need migration to open standards formats; being able to identify, then allocate sensitive records to appropriate storage option; ability to identify then prioritize or enhance the availability (backup, security and recovery) of records with "Vital", or "Sensitive" tags.

4. **Make automation possible through fields mapping**. By using a consistent structure of metadata fields in a profile, bags will be created with well structured consistent metadata fields and value. This makes it easier to map the bags' fields, values and collected data to a preservation system's field. Taking advantage of this automation possibility will reduce the data entry time when importing bags into a preservation system. This assumes that the preservation system is either BagIt compliant already (interoperable), or will be made to effectively know what to do with each part of the bags and each metadata field and its captured value (integration). Following are two screenshots of Bagger with the full list of metadata fields:

Screenshot 1: First set of metadata fields within IARA's accession profile
![Indiana Archives and Records Administration's Accession Profile in Bagger - screenshot 1 of 2](https://github.com/houzanme1/bagger/blob/master/Bagger_Digital-Records-Accession-IARA-INDIANA-profile_screen-1of2.PNG)


Screenshot 2: Second set of metadata fields within IARA's accession profile
![Indiana Archives and Records Administration's Digital Accession Profile in Bagger - screenshot 2 of 2](https://github.com/houzanme1/bagger/blob/master/Bagger_Digital-Records-Accession-IARA-INDIANA-profile_screen-2of2.PNG)

In both screenshots, the letter "R" signifies that that metadata field is required and a value must be entered before the bag can be finalized. The drop-down selection marked with "???" indicates, a value can be selected through clicks. Because one accession can come on multiple storage media/carriers, this field has been repeated five times (arbitrarily) to allow for multiple choices and entries, and can be further expanded. The number of media received, when entered with consistency, can help with easier media count or inventories. Before completing the bag, it is optional to choose the type of hash type (Md5, SHA1, etc.), for the digital objects or the metadata files. Once completed, Bagger also adds the size of the bag in Bytes and in Megabytes. Overall, when all required metadata are entered and the digital objects added, the bag can be completed. A successful bagging session process will see this message displayed: "Bag Saved Successfully". 

It is worth noting, perhaps, that IARA's accession profile, the generic accession profile or any profile available in Bagger can be used as is, if it meets the user's requirements. Or they can be further customized to fit institutional needs such as enforcing certain metadata, additional fields or to support other document forms (e.g. Audiovisual fields). As Bagger's metadata fields are extensible, a profile can be created to fit any given project. The more profiles available directly in Bagger, the better for the archival community who will have choices. IARA will appreciate comments or suggestions (at [erecords@iara.in.gov](mailto:erecords@iara.in.gov)).  

## How to Download and Use Bagger's Latest Version <LATEST>
Whenever a new version of Bagger is released you can download it from our github repository ([https://github.com/LibraryOfCongress/bagger/releases/latest] ( https://github.com/LibraryOfCongress/bagger/releases/latest)). You can also watch our repository so that you are automatically notified when there are new releases.

## Feedback and How to Contribute
We always welcome any feedback. Below are some recommended ways to provide feedback and to contribute:
* The Digital Curation Google Group (https://groups.google.com/d/forum/digital-curation) is an open discussion list that reaches many of the contributors to and users of this open-source project. 
* For any issues, please open a [github ticket](https://github.com/LibraryOfCongress/bagger/issues/new). 
* To contact a developer at The Library of Congress please email repo-dev@listserv.loc.gov
* If you would like to contribute to the code, please see our [Contributing notice](https://github.com/LibraryOfCongress/bagger/blob/master/CONTRIBUTING.md) and submit a [pull request](https://help.github.com/articles/creating-a-pull-request/)

## Credits
* John Scancella - Technical lead with The Library of Congress
* Tibaut Houzanme - Digital Electronic Records Specialist with the Indiana Archives and Records Administration 
* The generic profile has benefited greatly from the overall framework developed by the InterPARES Trust's prior studies on authenticity and metadata profile in applications. Our sincere thanks to Prof. Luciana Duranti, Corinne Rogers, Joseph T. Tennis (UW), Lyse Rowledge, Kat Timms (LAC), Scott Owens, and the InterPARES Trust Team for the permission to use part of their content, additional resources and useful comments they shared. Their contribution is of conceptual nature.
* The following colleagues helped improve the profiles from practician's perspective: Carol Kussmann (Digital Preservation Analyst at the University of Minnesota Libraries. Carol did substantial reviews and proofing of the metadata fields), Sarah Barsness (Digital Collections Assistant, Minnesota Historical Society) and Nick Connizzo (Digital Archivist, Vermont State Archives).

## Resources

The following resources have influenced the profile creation:

##### Application Profile for Authenticity Metadata
Rogers, C. & Tennis, J. [InterPARES 3 Project: General Study 15 – Application Profile for Authenticity Metadata (February 2012)](http://interpares.org/ip3/display_file.cfm?doc=ip3_metadata_application_profiles_final_report.pdf). Accessed 3/9/16 

##### Topics in Digital Preservation
InterPARES & ICA. Digital Records Pathways: Topics in Digital Preservation: Module 5: From ad hoc to Governed Appraisal Strategies for Gaining Control of Records in Network Drives / InterPARES / ICA, July 2012, Accessed 3/9/16 
[http://interpares.org/ip3/display_file.cfm?doc=ip3_canada_gs12_module_5_july-2012_DRAFT.pdf ](http://interpares.org/ip3/display_file.cfm?doc=ip3_canada_gs12_module_5_july-2012_DRAFT.pdf ). Accessed 3/15/2016
NB: Some of the wording in this resource were used with permission in the Json profile and drop-down menu.

##### Packaging Content with Bagger
United States Copyright Office. Packaging Content with Bagger: [BaggerForCAD instructions_v4](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwj0guXj4rjLAhWHzoMKHVFyCU4QFggdMAA&url=http%3A%2F%2Fcopyright.gov%2Fcad%2FBaggerForCAD_instructions_v4.ppt&usg=AFQjCNF-UOika3quGV9mPL5r7d5RKnNarA&sig2=1cataVHUBOm1Old2GHByGA), accessed 2/25/16  

##### All Digital Objects are Born Digital Objects 
Owens, T. All Digital Objects are Born Digital Objects [http://blogs.loc.gov/digitalpreservation/2012/05/all-digital-objects-are-born-digital-objects/](http://blogs.loc.gov/digitalpreservation/2012/05/all-digital-objects-are-born-digital-objects/). Accessed 3/1/16

##### Electronic Records Inventory
Grimm, S. & Houzanme, T. [Electronic Records Inventory: A CoSA Educational Webinar. June 10, 2014](https://www.statearchivists.org/download_file/view/364/635/). Accessed 2/28/16

##### Bagit Specification
IETF. [BagIt Specification Version 0.97, Draft 13, of January, 2016](http://tools.ietf.org/html/draft-kunze-bagit-13). Accessed 3/11/16 

## Further Notes on BagIt and Bagger
The Bagger application, created for the U.S. Library of Congress as a digital records packaging and ingesting tool, is based on the [BagIt Specification, Draft 13, version 0.97](http://tools.ietf.org/html/draft-kunze-bagit-13). BagIt is a "hierarchical file packaging format designed to support disk-based or network-based storage and transfer of arbitrary digital content". According to the specification, a bag consists of a payload (digital files) and tags (metadata) "intended to facilitate and document the storage and transfer of the bag.  "The name, BagIt, is inspired by the "enclose and deposit" method (ENCDEP), sometimes referred to as "bag it and tag it"." Further, the specs indicate that "BagIt is widely used for preserving digital assets originating from different domains". BagIt has been adopted for digital preservation by The Library of Congress, the Dryad Data Repository, NSF DataONE, the Rockefeller Archive Center. It is also used at these universities: Cornell, Purdue, Stanford, Ghent, New York and the University of California. BagIt has been implemented for, or written in Python, Ruby, Java, Perl and PHP. 