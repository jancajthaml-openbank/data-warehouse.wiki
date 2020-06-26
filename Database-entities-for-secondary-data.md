## Tenant
Partition (PK):
* name[string]


## Account
Partition (PK):
* Tuple(tenant[string], name[string])
Fields:
* currency[string]
* format[string]
Foreign Keys:
* of[Tenant]


## AccountBalanceChange
Partition:
* date[datetime]
Fields:
* amount[decimal]
Foreign Keys:
* of[Account]


## AccountBalanceSnapshot
Partition:
* date[datetime]
Fields:
* balance[decimal]
Foreign Keys:
* of[Account]
