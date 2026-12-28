# Harmonization

### Overview of Data Mapping

Data 360 Harmonization,

Translate Your system of record objects and fields into a common data model. In our scenario we ingested data from CRM and S3 but there can be many sources from where we can ingest the data, but whatsoever data we ingest we need to map that data in canonical data model of 360. Lets take example:

If you are ingesting Contact, Account from service cloud, Profiles, order from Ecom cloud or etc. And information can be same or diff in term of diff source. If we need to do unification then harmonization process is important at front. Under harmonization we map the data to data 360 model. 

<img width="1192" height="599" alt="image" src="https://github.com/user-attachments/assets/5963f472-7770-4e39-8696-f7b84b919582" />

Take an example:

From Ecomm you are getting profile data (FullName, DOB, Email) and Harmonized data Model has two objects given, Individual & CP Email (Contact Point Email) these are two entities available. Now we'll go map this input data from ECOMM to harmonized model.
Email gets mapped to CP Email field and other fields to Individual. (ref below diagram)

Harmonized model supports a lot more things. It Enable identity resolution and creation of Unified Profiles and many more as listed below.

<img width="1229" height="647" alt="image" src="https://github.com/user-attachments/assets/9f040959-bb8b-44d5-91b3-b9087220d8f4" />

We always perform mapping from DLO's to DMO's. 

<img width="1218" height="647" alt="image" src="https://github.com/user-attachments/assets/5d5ee672-2089-4a7c-a9d5-c60dd2ea3185" />

#### Relationships

Relations are configured to ensure all objects are tied back directly or indirectly to an entity that will be used in segmentation.
**Relationships are only aligned to DMO's. Nothing else!!** 

<img width="1207" height="542" alt="image" src="https://github.com/user-attachments/assets/cf15ccf8-295b-44c2-91b2-982138e75b15" />


#### Perquisite to be checked before data mapping. 

<img width="1182" height="604" alt="image" src="https://github.com/user-attachments/assets/8b90933d-2f5d-4a85-ab76-c759bf6a4633" />
<img width="1093" height="566" alt="image" src="https://github.com/user-attachments/assets/2d08657d-fc7e-438f-97f4-34bd32d0a0bb" />
<img width="1097" height="530" alt="image" src="https://github.com/user-attachments/assets/5b583c3f-f1c5-403d-a513-d1dd79abe93b" />

All these are connected to individual. Everything connected to Individual with the help of party!! In Salesforce Data Cloud, everything is connected through Party because Party acts as the common identity reference (relationship key) for a person or entity.

Think of Party as the central connection point that tells Data Cloud:

"All these records belong to the same person."

For example, one customer can have:
- Multiple email addresses.
- Multiple phone numbers.
- Multiple physical addresses.
- Social media identities.
- App identities.
- Government or other identification numbers.

<img width="1227" height="635" alt="image" src="https://github.com/user-attachments/assets/c2bdf3be-50d2-4be2-abab-0ebb49d592c3" />

<img width="1174" height="569" alt="image" src="https://github.com/user-attachments/assets/e03b1f8f-2618-46aa-8496-142066dda3ba" />

<img width="1142" height="496" alt="image" src="https://github.com/user-attachments/assets/8e59efb9-db12-42a9-b42e-70c39a7ec0c3" />

<hr>

### Data Mapping:

One DLO can be mapped to multiple DMO's! and one source DLO field can be mapped to the multiple DMO's field. But one DMO field can be mapped to one DLO field. 

<img width="1191" height="609" alt="image" src="https://github.com/user-attachments/assets/74649aae-f4a3-4fea-9770-fabff15eb5de" />

You can create the cardinality in DMO. In relationships of DMO you have Cardinality. 

<img width="1214" height="662" alt="image" src="https://github.com/user-attachments/assets/b8aea3a2-db32-4e73-81d9-b184a9ba52a9" />

<img width="1222" height="596" alt="image" src="https://github.com/user-attachments/assets/d1fa095f-1bcb-488e-8c5a-ffb1203aaec5" />


##### Lets map the DLO of contact to Few of DMOs

<img width="2452" height="1272" alt="image" src="https://github.com/user-attachments/assets/174e38d9-f52a-4315-b0a8-122c8c628e57" />


You can start from scratch but these are the one mapped by system!!

The important distinction is:
- Individual ID (PK): The primary key of the Individual record.
- Party on Individual: Represents the Individual's identity in the broader Party relationship model.
- Party on Contact Point objects: References the corresponding Individual/Party.
So, don't interpret Party as a separate parent object just because it appears on multiple objects.

Think of Party as the common relationship reference used by Data Cloud to associate identity-related records with an Individual.

<img width="3024" height="7606" alt="image" src="https://github.com/user-attachments/assets/51bfb883-c69f-434f-98e8-7274368ba473" />


<hr>

#### Map Booking Object

<img width="2964" height="1544" alt="image" src="https://github.com/user-attachments/assets/4d8e0706-aa3d-44c3-b28e-689e534d5624" />

Once you create the new DMO out of DLO, System will handle the mapping by its own.


#### Mapping for S3 Data streams

here for s3 data that we have injected we need to map it by our own. for eComm Customer Profile, Click Select Objects and add Contact Point Email , Individual and Party Identification.

It will map some of fields by default but in order to unify map the below fields.

<img width="693" height="371" alt="image" src="https://github.com/user-attachments/assets/a7bc7168-30e0-42ac-bb45-d6b8c6a2356e" />

**OBJECT: eComm Order**

The eComm Order data stream will need a few custom fields added to the target
DMO - Sales Order. We’ve already added custom fields to the object from the
mapping screen.

<img width="2984" height="1358" alt="image" src="https://github.com/user-attachments/assets/babfcd7e-ce63-4df1-b5fd-624c723b41ce" />

Now we need to setup the relationship, One Individual can have multiple orders So, In mapping section you'll have view relations button:

<img width="651" height="223" alt="image" src="https://github.com/user-attachments/assets/77814620-9193-4fdc-9d18-714149632cea" />


<img width="2840" height="1443" alt="image" src="https://github.com/user-attachments/assets/dcb84355-61d2-4de6-aa71-bb9e3cd4895e" />

<img width="2568" height="979" alt="image" src="https://github.com/user-attachments/assets/2dd61ced-4758-48b5-9a1f-84aa36f750f4" />

For eComm Line item:

<img width="2962" height="1254" alt="image" src="https://github.com/user-attachments/assets/3a6db6f2-faa1-4022-acab-d8e21fcaec9e" />

also add a new field named as "Loyalty Points" with type Number and map it with Ecom loyalty point field.


