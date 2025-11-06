Frequently Asked Questions for the 7Rivers Banking Demo built on Snowflake Intelligence


# Functional 
Q. Can I demo other use cases beyond what's described in the documentation?

A. Yes, the demo data set contains a rich set of data and relationships that includes customer demographics, banking branches, credit cards, loans, and credit scores

-------------------------------

Q. Not all checking and savings accounts have transactions, why is that?

A. For simplicity, only a subset of accounts have deposit, withdrawal, and transfer transactions. This may change in the future.

-------------------------------

Q. Snowflake Intelligence seems to treat percentages as decimals, is this a bug?

A. Yes and no. The percentages in the data are stored as decimal fractions, but the Agent generates decimals when computing percentages. This confuses the agent sometimes with the result being percentages displayed as extremely small values (e.g., 50% formatted as 0.5%)

-------------------------------

Q. I submitted a prompt that references the prior response but Snowflake Intelligence is acting like it has no knowledge of the prior responses / chat. Why is this happening?

A. Snowflake Intelligence will clear the chat session state after about 5 minutes of idle time - this is the root cause of the behavior. Currently, there is no way to adjust this timeout parameter. 

-------------------------------

# Technical

Q. Is the relationship of marketing documents to products defined in a table?

A. No, the relationships are semantically inferred by Cortex Agent

-------------------------------

Q. Where are the marketing documents located?

A. For simplicity, the marketing documents are located on an external stage hosted on Azure that is currently configured for public access. In a production deployment this stage would be secured using enterprise authentication, ideally SSO shared between Snowflake and the external stage to reduce / eliminate user login prompts.

-------------------------------
