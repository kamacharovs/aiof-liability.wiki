# Design

Design implementations about the liability microservice

**Liability type**

| PartitionKey (Name) | RowKey (PublicKey) |
| --- | ----------- |
| mortgage | 680c23b1-0181-4008-9447-86c1966e4e37 |
| house renovation | d9129220-c153-4c9d-963e-b2a064f78ad3|
| personal loan | fc55da9f-c7e9-4c0c-b4fa-4e6fddd61876|

**Liability**

| PartitionKey (UserId) | RowKey (Id) | PublicKey | Name | TypeName | Value |
| --- | --- | -------------------------------- | ---- | ------------- | ---- |
| 1 | 1 | 77a6cf16-d42d-4510-88ff-1419f5d438ad | loan | personal loan | 15690 |
| 1 | 2 | 9aeec119-dd63-406d-9dbd-3bdba76938ee | home 1 | mortgage | 234000 |

**LiabilityHome**

| PartitionKey (UserId) | RowKey (Id) | PublicKey | Name | TypeName | Value |
| --- | --- | -------------------------------- | ---- | ------------- | ---- |
| 1 | 1 | 4e4be8b0-bd44-466c-b38a-ba0e83fd1db8 | home 0 | mortgage | 15690 |
| 1 | 2 | 90793855-8b83-402c-a413-e07a7075ca1a | home 1 | mortgage | 234000 |
