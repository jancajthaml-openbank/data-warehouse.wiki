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

one can get list of account  by listing all directories under tenant.

for example for tenant `demo`

```
$ ls -la /data/t_demo
$ A B C
```

would yield 3 accounts `A`, `B` and `C`

to get account history one needs to start from account shapshot and then continue to list its respective events and reconstruct account state in given time.

Time part of this information is important to reconstruct "account balance through time"




