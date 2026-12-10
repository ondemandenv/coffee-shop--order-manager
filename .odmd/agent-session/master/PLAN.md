# PLAN — coffeeShopOrderManager @ b..master (Custom::CdkGithubWF)

## Goal
This enver's code should deploy stack `coffeeShopOrderManager--master` into account
`590184130740` / `us-west-1`, consuming the `coffee-shop-foundation` `b..master`
producers (`eventBus`, `eventSrc`, `configTableName`) declared by the typed contract
in `@ondemandenv/odmd-contracts-sandbox@0.0.63`.

## Trigger / run
- Session `1-manual`, run 1 of 20. Manual run; no trigger message. This is the first
  agent run of the session (no prior PLAN/handoff).
- Job status before this step: `failure` in step `buildProduces`:
  `cdk deploy coffeeShopOrderManager--master ... --parameters odmdDepRev={"@ondemandenv/odmd-contracts-sandbox":"^0.0.63"} ...`
  exit 1.

## What failed (verbatim evidence)
```
AWS::Events::Rule onWorkflowStartedrule7B16BADD CREATE_FAILED
Resource handler returned message: "Event bus coffeeshopfoundationmastercoffeeshopeventbus9830A5F7
does not exist. (Service: EventBridge, Status Code: 400 ...) (HandlerErrorCode: NotFound)"
```
Source: CloudFormation stack events for `coffeeShopOrderManager--master`
(`aws cloudformation describe-stack-events --region us-west-1 --stack-name coffeeShopOrderManager--master`).

The immediately preceding resource, the share-in, succeeded:
```
Custom::InputFromCentralSSM odmdsharein...bussrcshareinvalues64A0A934 UPDATE_COMPLETE
```
So the platform fetched the foundation-produced `bus-src` value; the value itself names
a bus that does not exist in this account/region.

## What I established
- Caller identity: account `590184130740`, region `us-west-1` (`aws sts get-caller-identity`).
  Contract `workspace1` = `590184130740`; foundation's contract enver also targets
  `workspace1` / `us-west-1`. So this is not a contract account/region mismatch.
- Stack is new and has never succeeded: CreationTime `2026-12-09T21:20:52Z`; deploy
  attempts at 21:21, 21:43 and 23:51 all failed on the same rule with the same missing
  bus name. This is not a one-off transient foundation deploy in progress.
- Platform-resolved share values in this job env:
  `ODMD_eventBus=coffeeshopfoundationmastercoffeeshopeventbus9830A5F7`,
  `ODMD_eventSrc=<same>`,
  `ODMD_configTableName=coffee-shop-foundation-master-configTable71CEAB13-1ULDBTBIF9YZ7`,
  `ODMD_countTableName=coffee-shop-foundation-master-countingTabletmp5CC72F45-WG88ZJEV47KK`.
  The config/count names are real-looking physical names; the bus value is the value
  being rejected as non-existent.
- Read the producer source (public repo `ondemandenv/coffee-shop--foundation@master`,
  `lib/coffee-shop--foundation-stack.ts`): it creates
  `new EventBus(this, 'coffee-shop-event-bus')` with no explicit name, then exports
  `eventBus.eventBusName` for both `eventBusSrc` and `eventBusSrc.source`. In
  aws-cdk-lib 2.173.2 `EventBus` defaults its physical name to `Names.uniqueId(this)`,
  which for foundation's stack id yields exactly
  `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7`. So the value is the correct
  intended physical bus name; the bus resource simply is not deployed in
  `590184130740`/`us-west-1`.
- `odmdDepRev` deployed is `{@ondemandenv/odmd-contracts-sandbox:^0.0.63}` and
  installed `node_modules/@ondemandenv/odmd-contracts-sandbox` is 0.0.63. The typed
  contract matches the code: `CoffeeShopOrderManagerEnver.eventBus` -> foundation
  `eventBusSrc`, `eventSrc` -> `eventBusSrc.source`, `configTableName` -> foundation
  `configTableName`.
- `lib/coffee-shop--order-manager-stack.ts` uses those three consumers exactly as the
  contract defines them. No code path in this repo creates the foundation bus or
  derives its name independently. (Minor, non-behavioural nit: the stack casts the
  enver to `CoffeeShopOrderProcessorEnver`; both enver classes expose the same
  consumers, so this does not affect synthesis or deploy.)
- Foundation sibling repos show no recent successful runs: GitHub Actions runs API
  returns `total_count: 0` for `coffee-shop--foundation` and for
  `coffee-shop--order-processor`; only the order-manager workflow has runs today (all
  failing). Consistent with the foundation enver not being deployed in this account.

## Conclusion
The order-manager code is in line with its contract. The deploy is blocked by an
upstream/deployed-state gap: the `coffee-shop-foundation` enver `b..master` is not
deployed (or its EventBus was deleted) in `590184130740`/`us-west-1`, while its central
share value still advertises bus `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7`.
Per the agent rules, do not work around this in order-manager (e.g. do not skip the
rule or create a local bus) — that would hide an upstream defect.

Needed action (outside this repo): deploy/repair `coffee-shop--foundation` `b..master`
in `590184130740`/`us-west-1` so its EventBus exists and its share-out is re-published;
then re-run this enver. If the platform/contract wants consumers to tolerate a producer
that is not live, that is a platform/contract change (e.g. only publish a `bus-src`
share for an enver whose stack deployed successfully), not an order-manager change.

## Changes made
- Only this `PLAN.md`. No application/contract/CI/npm changes.
- Note: working tree already had a mode-only change on `.scripts/build.sh` and an
  untracked `.npmrc` containing a CI token before this run; not produced by this run
  and not touched.

## First thing the next run should check
1. Is `coffee-shop-foundation--master` `UPDATE_COMPLETE` in `590184130740`/`us-west-1`?
2. Does EventBridge bus `coffeeshopfoundationmastercoffeeshopeventbus9830A5F7` exist
   there? If yes, just re-run the order-manager deploy (no code change). If no, the
   blocker is upstream and still stands.
