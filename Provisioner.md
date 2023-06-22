##### How is provisioning handled?

Each channel (et and tl) has an associated threshold and growth factor. The developer has the option of specifying these quanities to
best match the ETL-process they are implementing or used the default as defined by the ETLFramework.

- Data Unit: A single object or structure past to the channel that is required by the next E-T-L function.
- Threshold (int): When 
- Growth Factor (double): By what scale should the number of successive functions exist if a channel is considered "congested"
