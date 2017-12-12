# Unlocking CA accounts

Currently, when a new account is created, it's locked by default. Whenever an existing account is unlocked, it's unlocked for a specific amount of time (or even forever), being 300 seconds the default value. However, **for mining purposes only** we would expect the account to be permanently unlocked. Using the current `personal_unlockAccount` JSON-RPC method with an unlock duration of zero would unlock the account for other purposes besides mining, thus compromising security. Therefore, a new JSON-RPC method is added to unlock an account only for mining purposes, whose specification is shown below:

**personal_unlockMinerAccount**

Unlocks the given account only for mining purposes.

*Parameters*:

1. `Address`: Address of the account to be unlocked.
2. `Passphrase`: Passphrase of the account to be unlocked.
```
params: [
   '2eF08cE2429d83cd07801d482097a85ab0c89B6D',
   '1234'
]
```
*Returns*:

1. `Boolean`, an indication that the account was successfully unlocked.

In order to make things easier, a script is available to perform this task. The following is an example of its use:
```
unlockMinerAccount.sh http://127.0.0.1:8546 edde8656c35fcb7126c61fc6e2673734425a72bf
```
Upon execution, the passphrase associated to the account will be prompted.
