### Sample configuration

```yaml
# This value sets the initial balance of new banks
default-balance: 0

# 0 - Silent, 1 - Successful and cancelled transactions, 2 - ALL transactions
log-level: 1

### Language select
# (blank) = English (US)
lang: # More to come, can leave blank for now :)
```
### Explanation
> #### default-balance: `0`
> This value is referenced every time a new bank instance is created. Typically,
> this is once for any given clan, when `/clan bank` commands are initially run.

> #### log-level: `1`
> This value determines the verbosity of transaction logging in the console. Set
> to `0`, no transaction activity will be sent. `1` will print out fully-complete,
> successful transactions, as well as any cancelled pending transactions. `2` will
> log fully both completed and pending transactions with additional detail given
> regarding clanId.

> #### lang:
> This value is currently referenced once on reload, and while `null` for the moment
> will allow in the future selection of the plugin's message and menu language

An up-to-date copy of the base configuration can always be found [here](https://github.com/ms5984/ClansBanks/blob/master/src/main/resources/config.yml).