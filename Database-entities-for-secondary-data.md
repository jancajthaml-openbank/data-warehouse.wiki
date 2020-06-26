## Tenant
Partition + PK:
* name[string]


## Account
Partition + PK:
* Tuple(tenant[string], name[string])

Fields:
* currency[string]
* format[string]

Foreign Keys:
* of[Tenant]


## AccountBalanceChange
PK:
* Tuple(date[datetime], of[Account])

Partition:
* date[datetime]

Fields:
* amount[decimal]

Foreign Keys:
* of[Account]


## AccountBalanceSnapshot

PK:
* Tuple(date[datetime], of[Account])

Partition:
* date[datetime]

Fields:
* balance[decimal]

Foreign Keys:
* of[Account]
