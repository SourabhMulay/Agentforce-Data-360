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


