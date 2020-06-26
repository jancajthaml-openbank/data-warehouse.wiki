## Tenant
_comment: standalone real entity_

Partition + PK:
* name[string]


## Account
_comment: standalone real entity_

Partition + PK:
* Tuple(tenant[string], name[string])

Fields:
* currency[string]
* format[string]

Foreign Keys:
* of[Tenant]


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
