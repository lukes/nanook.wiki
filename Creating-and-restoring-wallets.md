### Creating a new wallet

Create a new wallet on your node:

```ruby
nanook = Nanook.new
wallet = nanook.wallet.create
```

### Restoring an existing wallet

If you own a wallet anywhere else on the Nano network and would like to use it on your node, you can restore the wallet. This will create a new wallet on the node (with a new wallet id) with its seed set to the [original wallet's seed](Wallet-seeds-vs-ids). Having the same seed as the original wallet will mean accounts created in the wallet will be exactly the same as those that were in the original wallet.

```ruby
nanook = Nanook.new
wallet = nanook.wallet.restore(seed, accounts: 1)
```

#### See

* [Wallet seeds vs ids](Wallet-seeds-vs-ids)

### Changing your wallet's default representative

Your wallet's [default representative](What-is-does-a-default-representative-for-a-wallet-do%3F) will be one of the official developer's representatives. A healthy Nano network will be as decentralized as possible, so the next step you should do after creating or restoring a wallet is to [choose a new representative](How-to-choose-a-new-representative) and set it as your wallet's default.

```ruby
wallet.change_default_representative(new_representative)
```

#### See

* [What does a default representative for a wallet do?](What-is-does-a-default-representative-for-a-wallet-do%3F)
* [How to choose a new representative](How-to-choose-a-new-representative)