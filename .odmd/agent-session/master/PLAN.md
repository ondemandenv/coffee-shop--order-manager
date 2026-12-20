# PLAN — coffeeShopOrderManager @ b..master (Custom::CdkGithubWF)

## Goal
Deploy stack `coffeeShopOrderManager--master` into account `590184130740` / `us-west-1`,
consuming the `coffee-shop-foundation` `b..master` producers (`eventBus`, `eventSrc`,
`configTableName`) declared by the typed contract
(`@ondemandenv/odmd-contracts-sandbox@0.1.16`, `contracts-lib-base@0.1.19`).

## Current status: BLOCKED on upstream producer `coffee-shop-foundation@b..master`
- Session `1-manual`, run 3 of 20.
- Job status before this step: failure at `cdk deploy coffeeShopOrderManager--master`
  (exit 1, `2026-12-20T02:43:46Z`) with tail `Cannot delete ChangeSet in status CREATE_IN_PROGRESS`.

### Root cause (verified with AWS, read-only)
The `Cannot delete ChangeSet in status CREATE_IN_PROGRESS` message is a **secondary** CDK
cleanup error after the CloudFormation deploy failed and rolled back. The actual failure is
in the stack events (`aws cloudformation describe-stack-events --region us-west-1
--stack-name coffeeShopOrderManager--master`):

- `2026-12-20T02:43:51Z` stack `UPDATE_IN_PROGRESS` (User Initiated, buildSrcRev `27c8fc0`).
- `04:43:55Z` share-in `Custom::InputFromCentralSSM` for
  `coffee-shop-foundation/b..master/bus-src` completed — it pulled the new upstream value.
- `02:44:01Z` `onWorkflowStartedrule7B16BADD` `AWS::Events::Rule` **UPDATE_FAILED**:
  `Event bus coffeeshopfoundationmissingbus does not exist. (Service: EventBridge,
  Status Code: 400) ... HandlerErrorCode: NotFound`.
- `02:44:02Z` stack `UPDATE_ROLLBACK_IN_PROGRESS`; `02:44:25Z` `UPDATE_ROLLBACK_COMPLETE`.
- Current stack status: `UPDATE_ROLLBACK_COMPLETE`, previous good rule restored. No change
  sets remain (`list-change-sets` -> `[]`).

The trigger itself reports the upstream share change:
`/odmd-share/coffee-shop-foundation/b..master/bus-src` (and its child `.../bus-src/ev-src`)
changed from `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7` to
`coffeeshopfoundationmissingbus`.

### Why this is upstream, not our code
- Typed contract (`OndemandContractsSandbox` 0.1.16): `CoffeeShopOrderManagerEnver.eventBus`
  is an `OdmdCrossRefConsumer` of `CoffeeShopFoundationEnver.eventBusSrc` (producer id
  `bus-src`), and `eventSrc` of `eventBusSrc.source` (`bus-src/ev-src`).
- `lib/coffee-shop--order-manager-stack.ts` consumes exactly those per contract:
  `EventBus.fromEventBusName(this, 'eventBus', myEnver.eventBus.getSharedValue(this))`
  and `source = myEnver.eventSrc.getSharedValue(this)`.
- The deployed stack at previous HEAD `f1db84a` was `UPDATE_COMPLETE` with the same code
  (see run 2). The only change is the foundation's published `bus-src` share value, which is
  now a placeholder/absent bus name, so CloudFormation cannot attach the EventBridge rule.
- The producer enver owns the `bus-src` output; this repo cannot and must not work around it
  (e.g. by hardcoding another bus name).

### Action taken
- No code change. Day-to-day state of this repo satisfies the contract; the blocker is the
  upstream producer's share output.
- Sending an `ODMD-REQUEST` to `coffee-shop-foundation@b..master` to publish a real,
  existing EventBridge bus name in `bus-src` (and `bus-src/ev-src` source) or restore the
  foundation stack/bus deployment.

## Next run (first thing to check)
1. Read the new `/odmd-share/coffee-shop-foundation/b..master/bus-src` value from the trigger
   (or resulting stack events). If it is no longer `coffeeshopfoundationmissingbus`, verify
   `coffeeShopOrderManager--master` deploy reaches `UPDATE_COMPLETE` in
   `590184130740/us-west-1`.
2. If still `coffeeshopfoundationmissingbus`, confirm the producer's requested fix is
   recorded in the handoff; do not resend a duplicate request.
