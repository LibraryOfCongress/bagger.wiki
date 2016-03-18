#Blog Entries

## What is Bagger?
Bagger is a digital records packaging and validation tool based on the BagIt Specification [Resource 2](#Resource-2). A BagIt-compliant tool allows users or senders and recipients of BagIt packages to verify that the digital contents in the created or received packages are what they are claimed to be, bitwise. During the bagging process, the digital files are stored in a specific folder. These files and the metadata are hashed to help validate their integrity. The LOC's Bagger is a Graphic User Interface (GUI) based implementation of the BagIt standard. It works in a wide variety of computing environment such as Windows, Linux and Mac because it is built on Java. Bagger's use for transfer or ingest of digital records is a much more usable tool by the average computer literate than a command-line implementation. For further notes on BagIt and Bagger, skip ahead [to the bottom of this blog](#Further-notes-on-BagIt). 

## Recent Technical Improvements and Benefits
Many improvements have been made to Bagger recently. Chief among them would be the ability to order your metadata sequence (bag-info fields) in the custom profiles, to achieve consistency in display and data entry. Other important benefits are the addition of new profiles, the switch to use Gradle as the new build system and Java version 1.7 and later.
* Adding more profiles to Bagger's versions going forward would give the user and archival communities more options. Also, users can compare various existing profiles and fields to decide on their own requirements.
* Using Gradle as the build system gives Bagger the advantage of using a domain specific language (DSL) that leads to concise, maintainable and comprehensible builds or versions. Gradle is quickly becoming the standard build system for java applications, thus it use contributes to future proofing Bagger's build system.
* Making Bagger work with at least Java 1.7 not only helps with security, but more importantly brings a [whole host of new and agile programming language features](https://www.oreilly.com/learning/java7-features) that allow for easier maintenance and performance improvement.
In addition to these changes, Bagger went through a general code cleanup and long standing bugs/issues were closed. This leaves us to address the new generic accession profile created and its benefits.

## A New Bag Creation or Digital Accession Profile
The Indiana Archives and Records Administration's accession profile has been included in the newest version of Bagger, to readily facilitate accessions or bagging of digital records for preservation. Overall, information about the intellectual and physical components of digital records' metadata were targeted. Five key topics transpire: context, identity and integrity of digital records plus their physical and logical characteristics [Resource 1](#Resource-1). The fields in these categories are not visibly delineated because of limitations in the code. However, their order and totality would meet or exceed the information requirements on most accession forms. Further, they address core issues that matters for decision-making with digital preservation. IARA enforced  many fields as mandatory that need to be filled out (e.g. Accession/TransferNumber), while leaving many more optional, if available. Optional fields may be left empty or, can be eliminated from screen view, if not needed. Other institutions can use or adapt the IARA's profile.

One of the key advantages of the IARA's profile is that it took advantage of the drop-down features to include metadata pre-identified values that can be selected. This will help describe with consistency, items such as media (e.g. CD, DVD), hash value types (e.g. MD5, SHA-1), classification (e.g. confidential), appraisal (values based on content)[Resource 6](#Resource-6) and curation lifecycle e.g. SIP, DIP, AIP). 

The justifications behind the generic metadata profile fields are four folds: 

1. **Easy to use, understandable and consistent metadata fields**. The metadata fields names use generally clear and simple terms that can be understood. The consistency in the order of the fields is also a benefit to data entry. The pre-identified values for the drop-down menus will help reduce data entry mistakes. The usability extends to the ability to search and find these values more easily once records are described and bags created.

2. **Adaptable to various institutional contexts and practices with optional fields**. Only six metadata fields are made mandatory for proper accession completion. The remaining metadata fields are optional to fill out. They may be eliminated from a session screen if not needed. This minimum level of required metadata deemed essential would meet most collecting institutions' goals, though each institution can adjust its own profile to add or enforce the collection of its own required metadata. Switching between "Required:false" to "Required: true" in the local Json file will be sufficient to achieve the desired outcome. Also, generic metadata fields from the main menu can be added, that draw from the BagIt specification. In addition, custom metadata fields can be created or added on the fly, if needed.

3. **Enable the collection of data points that matter for preservation decisions/actions**. For example, some of the reasons for collecting metadata values for preservation decision include the possibility for decision makers to: identify records that are available only in digital formats and treat them accordingly; locate records in proprietary digital formats that need migration to open standards formats; allocate sensitive records to appropriate storage location; prioritize or enhance the availability (backup, security and recovery) of records with "Vital", or "Sensitive" tags.

4. **Metadata fields may be mapped to preservation systems**. By using a consistent structure of metadata fields in a profile, bags will be created with well structured schema that responds to the need of most institutions. This makes it easier to map the bags' fields and content to those of a preservation system's. Taking advantage of this possibility will reduce the data entry time when importing bags into a preservation system. In doing so, the preservation system will be made to effectively know what to do with each part of the bags and each metadata field and its captured value. 

Bagger's generic accession profile can be used as is, or can be further customized to fit institutional needs such as enforcing certain metadata, additional fields for digital audio/video (e.g. audio/video length) or other document forms. Bagger's platform makes metadata fields extensible in a profile, and can used to include a variety of fields names that would work for any given project or considering standards such as METS, PBCore, EAD, or a custom field-naming scheme. Following are two screenshots of Bagger with the full list of metadata fields:

Screenshot 1: First set of metadata fields within IARA's accession profile
![Indiana Archives and Records Administration's Accession Profile in Bagger - screenshot 1 of 2](https://cloud.githubusercontent.com/assets/879085/13825458/0b21ed3e-eb89-11e5-9f57-a5932b934399.PNG)


Screenshot 2: Second set of metadata fields within IARA's accession profile
![Indiana Archives and Records Administration's Digital Accession Profile in Bagger - screenshot 2 of 2](https://cloud.githubusercontent.com/assets/879085/13825461/0f63e320-eb89-11e5-9c9a-ce2cd3e784fe.PNG)

In both screenshots, the letter "R" signifies that that metadata field is required and a value must be entered before closing the bag. The drop-down selection marked with "???" signifies that a value can be selected by clicking on the screen. Because one accession can come on multiple storage media/carriers, this field has been repeated five times (arbitrarily) to allow for multiple choices and entries, and can be further expanded. The number of media received, when entered with consistency, can help with easier media count. Before completing the bag, it is optional to choose the type of hash type (Md5, SHA1, etc.), for the digital objects or the metadata files. Once completed, Bagger also calculates the the size of the digital objects. Overall, once all the required metadata is entered, the digital objects are added, the bag can be completed to the specification of the repository. A successful bagging session process will see the "Bag Saved Successfully". 
It is worth mentioning perhaps, that any institution may, and are welcome to use IARA's profile included in the newest version of Bagger, change the pre-populated values such as addresses and contacts, make further modifications to meet its requirements and re-name the new version accordingly, to be included with future versions of Bagger. The more profiles available directly in Bagger, the better for the archival community who will have choices.

## How to download and use Bagger's latest version <LATEST>
Whenever a new version of Bagger is released you can download it from our github repository [here](https://github.com/LibraryOfCongress/bagger/releases/latest) or navigate to [https://github.com/LibraryOfCongress/bagger/releases/latest] . You can also watch our repository so that you are notified when there are new releases automatically.

## Feedback and how to contribute
We always welcome any feedback. Below are some recommended ways to provide feedback and to contribute:
* The Digital Curation Google Group (https://groups.google.com/d/forum/digital-curation) is an open discussion list that reaches many of the contributors to and users of this open-source project. 
* For any issues, please open a [github ticket](https://github.com/LibraryOfCongress/bagger/issues/new). 
* To contact a developer at the Library of Congress please email repo-dev@listserv.loc.gov
* If you would like to contribute to the code, please submit a [pull request](https://help.github.com/articles/creating-a-pull-request/)
* If you would like to contribute to the profile by suggesting changes, please access [Generic-Bagger-eRecords-Accession-profile.json](bagger-business/src/main/resources/gov/loc/repository/bagger/profiles/IARA-Indiana-Accession-profile.json)

## Credits
* John Scancella - technical lead with the Library of Congress
* Tibaut Houzanme - Digital Electronic Records Specialist with the Indiana Archives and Records Administration (Jim Corridan made the decision for the required fields in IARA's profile)
* The generic profile has benefitted greatly from the overall framework developed by the InterPARES Trust's prior studies on authenticity and metadata profile in applications. Our sincere thanks to Prof. Luciana Duranti, Corinne Rogers and the InterPARES Trust Team for the permission to use part of their content and for their sharing of useful additional resources mentioned below.
* The following colleagues helped improve the generic profile: Carol Kussmann (Digital Preservation Analyst, University of Minnesota Libraries), Luciana Duranti & InterPARES Education Modules and Metadata Team (Corinne Rogers, Joe Tennis from UW and Kat Timms from LAC), Sarah Barsness (Digital Collections Assistant, Minnesota Historical Society), Nick Connizzo (Digital Archivist, Vermont State Archives), Trevor Owens?

* These resources have influenced the profile creation:

##### Resource 1
Rogers, C. & Tennis, J. [InterPARES 3 Project: General Study 15 – Application Profile for Authenticity Metadata (February 2012)](http://www.interpares.org/mwg-internal/de5fs23hu73ds/progress?id=r5O6T35zr8ll3DTuRWBtdXaJpfydo86b9qIbZaD44mw,&dl). Accessed 3/9/16 

##### Resource 2
IETF. [BagIt Specification Version 0.97, Draft 13, of January, 2016](http://tools.ietf.org/html/draft-kunze-bagit-13). Accessed 3/11/16 

##### Resource 3
United States Copyright Office. Packaging Content with Bagger: [BaggerForCAD instructions_v4](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwj0guXj4rjLAhWHzoMKHVFyCU4QFggdMAA&url=http%3A%2F%2Fcopyright.gov%2Fcad%2FBaggerForCAD_instructions_v4.ppt&usg=AFQjCNF-UOika3quGV9mPL5r7d5RKnNarA&sig2=1cataVHUBOm1Old2GHByGA), accessed 2/25/16  

##### Resource 4 
Owens, T. All Digital Objects are Born Digital Objects [http://blogs.loc.gov/digitalpreservation/2012/05/all-digital-objects-are-born-digital-objects/](http://blogs.loc.gov/digitalpreservation/2012/05/all-digital-objects-are-born-digital-objects/). Accessed 3/1/16

##### Resource 5
Grimm, S. & Houzanme, T. [Electronic Records Inventory: A CoSA Educational Webinar. June 10, 2014](https://www.statearchivists.org/download_file/view/364/635/). Accessed 2/28/16

##### Resource 6
Digital Records Pathways: Topics in Digital Preservation: Module 5: From ad hoc to Governed Appraisal Strategies for Gaining Control of Records in Network Drives / InterPARES / ICA, July 2012, Accessed 3/9/16 
[http://interpares.org/ip3/display_file.cfm?doc=ip3_canada_gs12_module_5_july-2012_DRAFT.pdf ](http://interpares.org/ip3/display_file.cfm?doc=ip3_canada_gs12_module_5_july-2012_DRAFT.pdf )
NB: This source has been critical to the appraisal detail section and its wordings, used with permission, were maintained  mostly intact in the Json profile and drop-down menu.

##### Further notes on BagIt
The Bagger application, created for the U.S. Library of Congress as a digital records packaging and ingesting tool, is based on the [BagIt Specification, Draft 13, version 0.97](http://tools.ietf.org/html/draft-kunze-bagit-13). BagIt is a "hierarchical file packaging format designed to support disk-based or network-based storage and transfer of arbitrary digital content". According to the specification, a bag consists of a payload (digital files) and tags (metadata) "intended to facilitate and document the storage and transfer of the bag.  "The name, BagIt, is inspired by the "enclose and deposit" method (ENCDEP), sometimes referred to as "bag it and tag it"." Further, the specs indicate that "BagIt is widely used for preserving digital assets originating from different domains". BagIt has been adopted for digital preservation by the Library of Congress, the Dryad Data Repository, NSF DataONE, the Rockefeller Archive Center. It is also used at these universities: Cornell, Purdue, Stanford, Ghent, New York and the University of California. BagIt has been implemented for, or written in Python, Ruby, Java, Perl and PHP.  