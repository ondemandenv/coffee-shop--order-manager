status: continue
session: keep
reason: root cause is upstream producer coffee-shop-foundation@b..master publishing `coffeeshopfoundationmissingbus` as bus-src; stack rolled back, no local code change needed.
next: Check the new /odmd-share/coffee-shop-foundation/b..master/bus-src value from the trigger; if it is no longer coffeeshopfoundationmissingbus, verify coffeeShopOrderManager--master reaches UPDATE_COMPLETE in 590184130740/us-west-1; if unchanged, do not resend the request.
deploy: 27c8fc0e69c898d20a0f0026c3b1ae3058e57ebc
request: coffee-shop-foundation@b..master | Publish a real existing EventBridge bus name in bus-src (and source in bus-src/ev-src), or restore the foundation event bus; current value coffeeshopfoundationmissingbus causes EventBridge NotFound | coffeeShopOrderManager--master deploy at 2026-12-20T02:44:01Z failed on onWorkflowStartedrule7B16BADD: "Event bus coffeeshopfoundationmissingbus does not exist"; trigger shows /odmd-share/coffee-shop-foundation/b..master/bus-src changed old=coffeeshopfoundationmastercoffeeshopeventbus9830A5F7 new=coffeeshopfoundationmissingbus; stack is UPDATE_ROLLBACK_COMPLETE.
