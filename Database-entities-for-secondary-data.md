## Tenant
_comment: standalone real entity representing primary domain partition for all other data_

Partition + PK:
* name[string]

`on-conflict: if "name" is equal ok otherwise error`


## Account
_comment: standalone real entity representing existence of account name under given tenant with given meta data_

Partition + PK:
* Tuple(tenant[string], of[Tenant])

Fields:
* currency[string]
* format[string]
* last_syn_snapshot[int]
* last_syn_event[datetime]

Foreign Keys:
* of[Tenant]

`on-conflict: if "tenant + name" are equal then fill empty values only with non empty values present in insert otherwise error`


## AccountBalanceChange
_comment: should answer query of "account that changed balances in given interval by given amount constrains"_

PK:
* Tuple(date[datetime], of[Account])

Partition:
* date[datetime]

Fields:
* amount[decimal]

Foreign Keys:
* of[Account]

`on-conflict: if "date + of" are equal then sum "amount" otherwise error`


## AccountBalanceSnapshot
_comment: should answer query of "get balance at time"_

PK:
* Tuple(date[datetime], of[Account])

Partition:
* date[datetime]

Fields:
* balance[decimal]

Foreign Keys:
* of[Account]

`on-conflict: if "date + of" are equal then use latest "balance" otherwise error`
