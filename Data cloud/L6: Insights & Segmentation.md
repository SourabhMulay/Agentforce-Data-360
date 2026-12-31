# Data Insights

<img width="1223" height="641" alt="image" src="https://github.com/user-attachments/assets/64232c1a-ade0-4a11-95ab-070edd554b72" />

Exploring and analyzing the data! Metrics are what to measure and dimensions are how you can break it down while measuring. we'll be using metrics in data 360 most of time.

<img width="1117" height="575" alt="image" src="https://github.com/user-attachments/assets/e6ac1654-0ca6-457d-a638-0dbf861afb71" />

In directly lets say count(CaseId) is metrics and GROUPING BY customerID is "Dimension".

<img width="1202" height="645" alt="image" src="https://github.com/user-attachments/assets/72962cfe-9317-4aaf-9487-452cac45e93d" />

One important point here is that Only numeric measures are supported in this kind of aggregate functions. like max(Data) isn't supported if data is not numeric. 

There are two types of insight we can generate!

1. Calculated Insight

  Complex calculations based on store data.
  
3. Streaming Insight

   Complex calculations based on real time data.


<img width="1129" height="518" alt="image" src="https://github.com/user-attachments/assets/9ab926b9-0a98-4500-a697-d14dd8e9a99a" />


### Calculated Insights

<img width="1210" height="597" alt="image" src="https://github.com/user-attachments/assets/b5485b31-c643-4888-9776-751ab8daa064" />

Calculated Insight's output is a data object! you can reuse that output to be used in other insights. So it creates a Object out of it. and In case if you want to use output in segmentation or segments then it should Join back to the unified individual in its query.

#### 1. Why do we join Calculated Insight output back to Unified Individual?

Calculated Insights and Segmentation operate at different levels.

A Calculated Insight creates an aggregated data object containing calculated metrics. However, Segmentation needs to identify which individual customer each metric belongs to.

Therefore, we join the Calculated Insight output back to Unified Individual.

#### 2. Example: Customer Lifetime Value

##### Unified Individual

| Unified Individual ID | Name |
|---|---|
| UID-101 | Rahul |
| UID-102 | Amit |
| UID-103 | Priya |

##### Sales / Orders

| Customer ID | Order Amount |
|---|---:|
| UID-101 | 5,000 |
| UID-101 | 3,000 |
| UID-102 | 2,000 |
| UID-103 | 10,000 |
| UID-103 | 5,000 |

#### 3. Calculated Insight Output

Suppose we create a Calculated Insight to calculate total spending per customer.

| Unified Individual ID | Total Spending |
|---|---:|
| UID-101 | 8,000 |
| UID-102 | 2,000 |
| UID-103 | 15,000 |

Important points:

- Calculated Insight creates its own output data object.
- It stores calculated metrics.
- It can be reused by other Calculated Insights.
- It is not itself the Unified Individual profile object.

#### 4. Why Join Back to Unified Individual?

Suppose the marketing team wants to create a segment:

**Target customers whose lifetime spending is greater than ₹10,000.**

The Calculated Insight knows the spending amount, but segmentation needs to identify the customer profiles that qualify.

##### Relationship

| Unified Individual ID | Name | Total Spending | Segment |
|---|---|---:|---|
| UID-101 | Rahul | 8,000 | No |
| UID-102 | Amit | 2,000 | No |
| UID-103 | Priya | 15,000 | Yes |

The join establishes the relationship between the calculated metric and the customer profile.

#### 5. What Happens If You Don't Join?

Suppose your Calculated Insight only contains:

| Customer ID | Total Spending |
|---|---:|
| UID-101 | 8,000 |
| UID-102 | 2,000 |
| UID-103 | 15,000 |

You can reuse this data in other calculations.

However, to use the metric as a customer-level segmentation attribute, you need a relationship to the Unified Individual profile.

Without the required profile relationship, the segmentation engine cannot use the metric as a related profile attribute in the intended way.

#### 6. Conceptual SQL Example

```sql
SELECT
    ui.Id,
    ui.Name,
    ci.TotalSpending
FROM UnifiedIndividual ui

JOIN CustomerLifetimeValue ci
    ON ui.Id = ci.UnifiedIndividualId

WHERE ci.TotalSpending > 10000
```

This identifies customer profiles whose calculated spending exceeds ₹10,000.

Note: This is illustrative SQL. Actual Data 360 object and field names depend on your configuration.

#### 7. Calculated Insight vs Segmentation

| Calculated Insight | Segmentation |
|---|---|
| Calculates metrics | Identifies customers |
| Creates an output data object | Uses profile-linked attributes |
| Can be reused in other insights | Uses metrics to filter profiles |
| Does not automatically become a profile | Needs a relationship to the target profile |

#### 8. Key Takeaway

Calculated Insight produces the **WHAT**:

- Customer spending
- Order count
- Average order value
- Lifetime value

Unified Individual provides the **WHO**:

- Which customer?
- Which unified profile?
- Which individual qualifies?

Joining them allows Data 360 to answer:

**Which customers have these calculated characteristics?**

That is why joining the Calculated Insight output back to Unified Individual is important for customer-level segmentation.

<hr>

### Streaming Insights

<img width="1187" height="560" alt="image" src="https://github.com/user-attachments/assets/5b8887df-3a96-47b3-94fa-6ae80e0741cb" />

For the set of time like the window can be (1 hour to 24 hours) in that window you'll be analyzing the streaming data for the Insights. 

<img width="1135" height="525" alt="image" src="https://github.com/user-attachments/assets/7e324a59-d006-4c0b-b989-6468d5308d86" />


**Difference:**

<img width="1196" height="625" alt="image" src="https://github.com/user-attachments/assets/fc7114e9-7b2e-4b71-a4fa-5b9f2ed9150d" />


<img width="1188" height="543" alt="image" src="https://github.com/user-attachments/assets/046758a9-3c92-4aab-82fd-26d8d6f7d191" />

<hr>

## SQL

I am covering this in detailed in section: <a href="https://github.com/SourabhMulay/Agentforce-Data-360/tree/main/Complete%20SQL"> SQL </a>


JOINS:

<img width="1216" height="638" alt="image" src="https://github.com/user-attachments/assets/67dc13f6-d85f-43c5-81ad-bda5663654c0" />
