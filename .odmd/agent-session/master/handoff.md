status: blocked
session: keep
reason: order-manager code matches its contract; deploy is blocked because the foundation-owned event bus `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7` does not exist in 590184130740/us-west-1. The share-in succeeded, so the `coffee-shop-foundation` b..master enver is not deployed there (or its bus was deleted) while its central share value is stale.
next: Verify `coffee-shop-foundation--master` is UPDATE_COMPLETE in 590184130740/us-west-1 and that bus `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7` exists; if it exists, just re-run the order-manager deploy, otherwise deploy/repair foundation b..master first. No order-manager code change is pending.
deploy: none
