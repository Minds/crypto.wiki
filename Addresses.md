### Rinkeby Testnet

| Contract   | Address                                    | Owner                                      | Notes |
| ---------- | ------------------------------------------ | ------------------------------------------ | ----- |
| Token      | 0xf5f7ad7d2c37cae59207af43d0beb4b361fb9ec8 | 0xbcd663a8bd5b8207685cadce3203979aeb7fb725 |       |
| Wire       | 0xdcb61cce961da699d20c50f45e45a571737d1ba3 | 0xbcd663a8bd5b8207685cadce3203979aeb7fb725 | Requires storage being authorized |
| Boost      | 0xad6c30d7995484aef9465b3c41cfae1994be7124 | 0xbcd663a8bd5b8207685cadce3203979aeb7fb725 | Requires storage being authorized |
| Boost Storage | 0xd6789ef3aef57e88c42e021d90faf176b3a033aa | 0xbcd663a8bd5b8207685cadce3203979aeb7fb725 | `boostStorage.modifyContracts('0xad6c30d7995484aef9465b3c41cfae1994be7124', true);` |
| Withdrawal | 0x4d09aa10ec584ff102e5e2da96888ac0dc6048f2 | 0xbcd663a8bd5b8207685cadce3203979aeb7fb725 | Needs approval to issue tokens from another address   |   
| TDE        | 0x1d88095afea73bd65f8ceb2fe2ed98737d3b2833  |                                                                  | Tokens need assigning. Owner needs re-assigning too. `tde.transferOwnership('0x05531Eb827B540aEB3DbEb9b522d2516AEb3A445')` |