status: done
session: keep
reason: upstream coffee-shop-foundation restored a valid bus-src value; stack coffeeShopOrderManager--master is UPDATE_COMPLETE with no local code change needed.
next: nothing
deploy: fb06609e15369954a6db47c85c8692f3e6b7d717
request: coffee-shop-foundation@b..master | Publish a real existing EventBridge bus name in bus-src (and source in bus-src/ev-src), or restore the foundation event bus; current value coffeeshopfoundationmissingbus causes EventBridge NotFound | coffeeShopOrderManager--master deploy at 2026-12-20T02:44:01Z failed on onWorkflowStartedrule7B16BADD: "Event bus coffeeshopfoundationmissingbus does not exist"; trigger shows /odmd-share/coffee-shop-foundation/b..master/bus-src changed old=coffeeshopfoundationmastercoffeeshopeventbus9830A5F7 new=coffeeshopfoundationmissingbus; stack is UPDATE_ROLLBACK_COMPLETE.
