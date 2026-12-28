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

