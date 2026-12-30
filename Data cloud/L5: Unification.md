# Unification

#### Profile Unification Process

Identity Resolution builds a Unified profile. Suppose you have multiple data sources connected and you have diff information in service profile, Marketing profile then Guest checkout and commerce checkout and also community profile. Maybe you're using different emails and maybe added phone numbers somewhere or not. Like diff phone numbers, multiple emails, social media handle. 

Identity resolution uses matching rule or logics to identify that multi source data is same person or diff one. So once matches found then data 360 link all those records together. One unified profile gets created. and in reconciliation process we define what information needed to be linked with the unified profile.

<img width="1182" height="535" alt="image" src="https://github.com/user-attachments/assets/23d2a71c-761e-472a-af56-59a2b2e38ef5" />

Now before the identity resolution, You must have better understanding of the data. Once you have identity of data then you'll go ahead and configure the matching rule. Then configure the reconciliation rules (if attribute conflict then specify how to reconciled) and validate the result in the end. 

<img width="1214" height="614" alt="image" src="https://github.com/user-attachments/assets/893848c7-eb4a-4b80-991a-1a34c7ca4f44" />


If we are defining multiple condition to map then it's a strict matching! outcome depends on how tight or loosen your matching rules are. there are no guidelines tho from salesforce. If too many parameters needed to matched then go for strict one.

<img width="1182" height="512" alt="image" src="https://github.com/user-attachments/assets/e370c378-d961-4f01-b984-30f824b52fef" />


Once identity resolution has been done then reconciliation process defined what stays and what goes. 

<img width="1190" height="539" alt="image" src="https://github.com/user-attachments/assets/86bd3a6e-887e-454a-9900-7eb4101338ff" />

Validate the results after reconciliation because there can be mal matches. You can run identity resolution at any time if needs changes in matching process or reconciliation process. 


<hr>

## Terminologies we use in Identity Resolution

<img width="1103" height="527" alt="image" src="https://github.com/user-attachments/assets/10df6077-0ad8-42c7-9c3a-8abdc2490ab5" />

What Unified profile really mean?? (Single Customer Consolidated Record)

<img width="1129" height="630" alt="image" src="https://github.com/user-attachments/assets/75e41bda-d522-4811-8a8d-3120c403bf2a" />

You'll be using this for task like segmentation and activation where you'll be sending data to external systems.

#### Resolution Ruleset

Resolution contains matching and reconciliation rules. and both are in that ruleset. Important things to remember is that you must have a matching rule. matching rule and reconciliation rule must be the part of ruleset and scheduling it is mandatory. 

Suppose you are deleting the ruleset? All the dependancies and unified profiles will get erased. Once you delete resolution rule set it will erase all the operations along.

<img width="1117" height="587" alt="image" src="https://github.com/user-attachments/assets/9f6de05c-f6c0-4c02-9c07-bb6354afdd54" />


#### Match rules

<img width="1174" height="557" alt="image" src="https://github.com/user-attachments/assets/18371ff8-fdfb-4b7a-a115-4d4bdb44f9e7" />


**Default Match Rules:**

<img width="1070" height="553" alt="image" src="https://github.com/user-attachments/assets/48f94f48-cf91-453e-bf00-05f407bd5cb5" />

You can also create own custom rules! (Exact and fuzzy matches)

<img width="1177" height="611" alt="image" src="https://github.com/user-attachments/assets/83788c36-a698-49b0-9f8e-606109789c26" />

#### Exact Match Method: (Two values exactly same)

exact match is case insensitive.

<img width="1084" height="567" alt="image" src="https://github.com/user-attachments/assets/c29b2bd6-5fc8-4c06-ac87-06ac4e3976ae" />

#### Exact Normalised Match

It just normalized the data first before matching. (Not available for all the fields or objects)

<img width="1192" height="584" alt="image" src="https://github.com/user-attachments/assets/53586cdb-533f-44f7-9e3f-57abb7a251ed" />

#### Fuzzy match with precisions 

When values are not exactly same but can be same in term of pronunciation, spelling or meaning. It's available for first name field of individual Object. 

<img width="1202" height="622" alt="image" src="https://github.com/user-attachments/assets/ce6b8220-f2d8-491d-b563-e34ff954db8e" />

<hr>

### Identity Resolution Object Model

What will happen after identity resolution is completed? System does create additional DMO's after the identity resolution. It creates Unified Individual DMO & Unified Link DMO (Link objects). Like Multiple Link Object are created under Identity resolution process. Unified Individual represent unique customer with UUID. 

Unified Link: It's something using which you bridge the gap between unified data. So we did took the analogy of Key Ring. So how the key ring will always be linked to your keys? for that you have to leverage the unified link object. 

The easiest way to understand it is:
- Individual: Represents a person from a particular data source.
- Unified Individual: Represents the consolidated person after Identity Resolution.
- Unified Link: Maintains the connection between the original Individual records and the Unified Individual.

Think of Unified Link as a mapping or bridge between source records and the unified customer profile.

Suppose the same customer exists in three different systems.

| Source         | Individual ID | Name  | Email            |
| -------------- | ------------- | ----- | ---------------- |
| Salesforce CRM | IND-101       | Rahul | rahul\@gmail.com |
| Commerce       | IND-202       | Rahul | rahul\@gmail.com |
| Marketing      | IND-303       | Rahul | rahul\@gmail.com |

Identity Resolution identifies that all three records belong to the same person.

<img width="1714" height="1222" alt="image" src="https://github.com/user-attachments/assets/0415812c-c7fa-45ba-80c7-34a2368cd26c" />


**What fields does Unified Link contain?**

Salesforce provides fields such as:

| Field | Meaning |
|---|---|
| `SourceRecordId__c` | Original source record ID |
| `UnifiedRecordId__c` | ID of the unified record |
| `ssot__DataSourceId__c` | Identifies the data source |
| `ssot__DataSourceObjectId__c` | Identifies the source object |
| `CreatedDate__c` | When the link record was created |

## Example: Unified Link Individual

| SourceRecordId | UnifiedRecordId |
|---|---|
| IND-101 | UID-9001 |
| IND-202 | UID-9001 |
| IND-303 | UID-9001 |

<img width="1095" height="226" alt="image" src="https://github.com/user-attachments/assets/848ec88f-8e4b-4c43-b8bd-78065dce774f" />


Example:

<img width="1206" height="628" alt="image" src="https://github.com/user-attachments/assets/553ce196-1649-4106-a193-7260148755b4" />


Question: Why does Salesforce keep the original source record reference even after creating a Unified Individual?

Because Data 360 should consolidate customer identity without losing the relationship with the original systems.The Unified Link preserves the association between the unified customer and the original source records.

<hr>

## Configure Identity Resolution

<img width="2991" height="1519" alt="image" src="https://github.com/user-attachments/assets/eb940d52-7634-459b-87e8-d102c2fd1de4" />

Click New and create a ruleset!

<img width="2395" height="1220" alt="image" src="https://github.com/user-attachments/assets/c75ee7d9-a9d6-4bb4-8f33-a7e5ca2ea823" />

<img width="2393" height="1207" alt="image" src="https://github.com/user-attachments/assets/e5d786bd-850d-4af2-9485-edbb703dd220" />


Click on configure to configure the matching rule.

<img width="2498" height="1355" alt="image" src="https://github.com/user-attachments/assets/657f28a2-cb13-48a4-88aa-351a0284fc50" />

<img width="2323" height="1412" alt="image" src="https://github.com/user-attachments/assets/c25aec83-c64b-4ce8-b543-8c159dde25fb" />

<img width="2273" height="1393" alt="image" src="https://github.com/user-attachments/assets/5fee98de-3709-46c6-bed2-2e947af3b329" />

<img width="2267" height="1400" alt="image" src="https://github.com/user-attachments/assets/9d798f7c-12c3-43fb-bc63-31fedc2aaab3" />

Custom Match Rule:

<img width="2285" height="1481" alt="image" src="https://github.com/user-attachments/assets/29f0f4e7-46bf-4ca6-8ccf-38b09b6ec2b2" />
<img width="1700" height="1382" alt="image" src="https://github.com/user-attachments/assets/949a723a-fd95-4e13-acf7-c111b0427ece" />

Edit the Reconciliation rule default and you can set it priority wise.

<img width="2429" height="1011" alt="image" src="https://github.com/user-attachments/assets/73eaeb3a-3025-49c5-82dd-aa3e8b21014a" />

<img width="2739" height="1186" alt="image" src="https://github.com/user-attachments/assets/e430d1ba-dcba-423b-a211-053a7b225b7a" />


Click on Run Ruleset button to execute or schedule the run. It might take 30 mins.


<hr>

## Result of Identity Resolution

There is no % of figure to define the % of unification good or bad. Too higher matching rate or too low matching rate is not good because either you had matched nothing or you may have matched anything. 

**Overview of Consolidation Rate**

CR is amount by which source profiles combined to produce Unified profiles.

CR calculated as :

> ## 1 - (Number of Unified Individuals / Number of Source Individuals)

Imagine you have 10 source records, after consolidation (based on fuzzy name and email). you get 7 unified profiles. Resulting in CR of 30%, meaning 3 individual profiles were combined. 

So it nothing but how many records got diluted. like out of 10 if we get 2 records then can we say that 8 records got diluted to make 2. so total success rate or dilution rate is 80%.


<img width="1158" height="578" alt="image" src="https://github.com/user-attachments/assets/1aaa0fa4-b10b-4734-821c-014a5ab6828e" />

<hr>

<img width="1168" height="545" alt="image" src="https://github.com/user-attachments/assets/afa93190-4202-4356-910a-5c63161d576c" />


