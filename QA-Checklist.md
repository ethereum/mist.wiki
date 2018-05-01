This is a manual checklist for testing Mist and Ethereum Wallet beyond what our automated end-to-end tests are currently capable of. It should, at a minimum, be used prior to new releases as a final vote of confidence.

---

### Accounts

- create an account
  - check pw form validations and creation state
- delete a wallet
  - check accounts updated correctly

### Transactions

- send a tx to new account
  - check gas calculation, live tx updates and link to etherscan
- 'send all' from an account
  - check that value is correctly calculated
- create a wallet contract
  - check live updates
- send to and from a wallet contract

### Contracts

- deploy an erc20 token contract
  - code: [https://ethereum.org/token](https://ethereum.org/token)
- send a erc20 token
- execute a contract function

### Networks

- switch networks
  - check accounts updated correctly
- switch sync modes


### Misc

- change the application language