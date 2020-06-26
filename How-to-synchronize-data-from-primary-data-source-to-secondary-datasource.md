# Assumsions

given storage lives at `/data`

---

# Tenants

### explore tenant names

one can get list of tenants by listing all directories at `/data` and strip `t_` prefix

for example
```
$ ls /data
$ t_demo t_sample t_foo
```
would yield 3 tenants `demo`, `sample` and `foo`

---

# Accounts

### explore account names

one can get list of account  by listing all directories under tenant.

for example for tenant `demo`

```
$ ls -la /data/t_demo/account
$ A B C
```

would yield 3 accounts `A`, `B` and `C`

### obtain meta data

to get meta data of e.g. account `A` one needs to parse first line of first snapshot, first snapshot filename is guaranteed to be `0000000000`

```
$ cat /data/t_demo/account/A/snapshot/0000000000'
$ EUR IBAN_F
0
0
```

first line is in format `[Currency] [Format]_[IsBalanceCheck]`
* "currency" can be obtained by slicing [0:3] characters (first 3 chars are guaranteed to be currency)
* "format" can be obtained by slicing [4:-2] characters (first 4 chars and last 2 chars are guaranteed not to be format)

### obtain account balance changes

to get account history one needs to start from account shapshot and then continue to list its respective events and reconstruct account state in given time.

Time part of this information is important to reconstruct "account balance through time"




