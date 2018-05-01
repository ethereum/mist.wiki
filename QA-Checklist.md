This is a manual checklist for testing Mist and Ethereum Wallet beyond what our automated end-to-end tests are currently capable of. It should, at a minimum, be used prior to new releases as a final vote of confidence.

---

- create an account
  - check pw form validations and creation state
- send a tx to new account
  - check gas calculation, live tx updates and link to etherscan
- send an erc20 token
- 'send all' from new account back
  - check that value is correctly calculated
- create a wallet contract
  - check live updates
- send to and from a wallet contract
- switch networks/sync modes
  - check accounts updated correctly
- delete a wallet
  - check accounts updated correctly
- (deploy and) execute a contract function from the wallet