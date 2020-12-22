### Clans[Banks] currently uses the following permission nodes:
- `clans.banks.*` - Grant all permissions (currently assigns only to `clans.banks.use.*`)

- `clans.banks.use` - Grant access to basic Clans[Banks] functionality
  - Currently, this simply assigns `true` `clans.banks.use.balance`
- `clans.banks.use.balance` - Grant access to `/clan bank balance`
- `clans.banks.use.deposit` - Grant access to `/clan bank deposit`
- `clans.banks.use.withdraw` - Grant access to `/clan bank withdraw`

- `clans.banks.use.*` - Grant ALL of the `.use` permissions above (balance, deposit, withdraw)