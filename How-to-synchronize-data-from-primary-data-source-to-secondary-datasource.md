# Assumsions

given storage lives at `/data`

# Tenants

one can get list of tenants by listing all directories at `/data` and strip `t_` prefix

for example
```
$ ls /data
$ t_demo t_sample t_foo
```
would yield 3 tenants `demo`, `sample` and `foo`

# Accounts

## explore account names

one can get list of account  by listing all directories under tenant.

for example for tenant `demo`

```
$ ls -la /data/t_demo/account
$ A B C
```

would yield 3 accounts `A`, `B` and `C`

## obtain meta data

to get meta data of such account `A` one needs to get its first snapshot and parse its first line

```
$ cat /data/t_demo/account/A/snapshot/0000000000'
$ EUR IBAN_F
0
0
```

first line is in format `[Currency] [Format]_[IsBalanceCheck]`

## obtain account balance history

to get account history one needs to start from account shapshot and then continue to list its respective events and reconstruct account state in given time.

Time part of this information is important to reconstruct "account balance through time"




