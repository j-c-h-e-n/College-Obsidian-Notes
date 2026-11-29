Propose 2–3 candidate features you would engineer from the SecureBank dataset. For each feature, explain:

- Provide figures as to why these features could help distinguish fraud from normal activity.
- Explain how you would transform these features.
- Any risks or limitations (e.g., potential bias, data leakage, or difficulty in calculating it in real time).


1. Geographical haversine distance.
	- To add onto last week's discussion, a feature I would create is a geographical relationship between fraudulent transaction. We can accomplish this by calculating the haversine distance from customer to merchant coordinates. Typically, legitimate transactions occur close to where the card user lives. Fraudulent transactions are much more likely to occur in unlikely locations, such as those at a significant distance from a person's home, such as in a foreign country. 
	- This feature would be transformed from customer lat-long coordinates and merchant coordinates (merch_lat, merch_long) via the haversine function.
	- There can be potential risks of inappropriately flagging legitimate transactions when the user is on travel/vacation, and inadvertently rejecting transactions.
2. Time trends.
	- Another feature that can be implemented relates to time and learning usual transaction hours from the user. This involves considering what is a normal awake time for a person based on their geographical position. Their time zones can be calculated from this, revealing, from a normalized time standpoint, when they are typically active and using their cards. The reason being, it is highly unlikely a user is completing purchases late at night, and even more unlikely for them to realize fraud is actively occuring.
	- This feature can be calculated from trans_date_trans_time where we normalize this time against a chosen global time (unless the date-time is already normalized). Then we apply the knowledge we have of the user's residential location through their latitude and longitude, creating an "awake_time" profile of every user, allowing us to better flag potentially fraudulent transactions during hours of sleep.
	- This feature runs the risk of accidental flagging of fraudulent transactions for when the user undergoes an abnormal schedule, having legitimate transactions during hours that would normally be flagged.
