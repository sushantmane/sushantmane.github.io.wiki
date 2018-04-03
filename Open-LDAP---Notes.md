**Source: http://www.zytrax.com/books/ldap/**

### LDAP - Lightweight Directory Access Protocol
* LDAP is about Data access
* X.519 -- which defined DAP (Directory Access Protocol), the protocol for accessing a networked directory service.

* LDAP - broadly - differs from DAP in the following respects:
 * TCP/IP is used in LDAP - DAP uses OSI as the transport/network layers
 * Some reduction in functionality - obscure, duplicate and rarely used features in X.519 were dropped.
 * Replacement of some of the ASN.1 (X.519) with a text representation in LDAP (LDAP URLs and search filters).

###  LDAP Overview
* Technically, LDAP is just a protocol that defines **the method by which directory data is accessed**.
* Necessarily, it also defines and describes **how data is represented in the directory service (the Data (Information) Model)**.
* Finally, it defines **how data is loaded (imported) into and saved (exported) from a directory service (using LDIF)**. 

* LDAP does not define how data is stored or manipulated. Data storage and access methods are automagical processes as far as the standard is concerned and are generally handled by back-end modules (typically using some form of transaction database) within any specific LDAP implementation.

* LDAP defines four models
 * **Information Model(Data Model)**:  defines how the information or data is represented in an LDAP enabled system - this may, or may not, be the way the data is actually stored on physical media since such details lie outside the scope of the LDAP standards as described above.
 * **Naming Model**: defines all that 'dc=example,dc=com' stuff
 * **Functional Model**: read, search, write or modify
 * **Security Model**: to control, in a very fine-grained manner, who can do what to which data. This model also encompasses wire-level security such as TLS/SSL.

#### Important points:

* LDAP does not define how data is stored, only how it is accessed. BUT most LDAP implementations do use a standard database as a back-end and indeed OpenLDAP offers a choice of back-end database support.

* When you talk to an LDAP server you have no idea where the data comes from: in fact, the whole point about the standard is to hide this level of detail. In theory, the data may come from one OR MORE local databases or one OR MORE X.500 services (though these are about as rare as hen's teeth these days).
Where and how you access the data is an implementation detail and is only important when you define the operational configuration of your LDAP server(s).

* Keep the two concepts - **access to the LDAP service** and **operation of the LDAP service** - very clearly separate in your mind.
When you design a directory based system figure out what you want it to do (the data organization) and forget the implementation.
Then figure out as a second phase where the data is and how and where you want to store it - during LDAP operational configuration.

* A number of commercial database products provide an LDAP view (an LDAP wrapper or an LDAP abstraction) of relational or other database types.

#### LDAP Information (Data or Object) Model
- LDAP enabled directories use a data model that represents the data as a hierarchy of objects.
- **Object Tree Structure**
 - Data is represented in an LDAP system as a hierarchy of objects, each of which is called an entry.
 - The resulting tree structure is called a Directory Information Tree (DIT). The top of the tree is commonly called the root (a.k.a base or the suffix).
 - Each entry in the tree has one parent entry (object) and zero or more child entries (objects). Each child entry (object) is a sibling of its parent's other child entries.
 - Each entry is composed of (is an instance of) one or more objectClasses. Objectclasses contain zero or more attributes. Attributes have names (and sometimes abbreviations or aliases) and typically contain data (at last!).
  
 - Summary:
   - Each Entry is composed of one or more objectClasses
   - Each objectClass has a name and is a container for attributes (its definition identifies the attributes it may or must contain)
   - Each Attribute has a name, contains data, and is a member of one or more objectClass(es)
   - When the DIT is populated each entry will be uniquely identified (relative to its parent entry) in the hierarchy by the data it contains (in its attributes which are contained in its objectClasses(es)).

###ObjectClasses
 - essentially, containers for attributes and are described using in their ASN.1 definitions
 - each objectClass has a unique name.
 -  objectclasses have three more characteristics:
    - The objectclass defines whether an attribute member MUST (mandatory) be present or MAY (optional) be present.
    - Each objectclass has a type which may be STRUCTURAL, AUXILLIARY or ABSTRACT. There must be one, and only one, STRUCTURAL objectClass in an entry and that there may be zero or more AUXILIARY objectClasses.
    - An objectclass may be part of a hierarchy in which case it inherits all the characteristics of its parent objectclass(es) (including all its contained attributes).

 - **objectClasses are containers and control what attributes can get added to each entry but otherwise tend to stay in the background as far as accessing and interrogating (searching) the DIT is concerned. Attributes and entries are the really visible elements.**
 
 - _Uniqueness: Every name used in LDAP is unique. Each objectClass has a unique name, but it goes further than that. The unique objectClass name (or the name of any other LDAP thingy) is also a unique-in-LDAP name. There is an objectClass with the unique name of person, but it is also a unique-in-LDAP name. There is no attribute named person (or any other object type for that matter)._

