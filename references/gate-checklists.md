# Gate Checklists

## DEVELOPMENT_STAGE_PRODUCT_GATE

Use when the product is still under active development.

Check:

- source-of-truth docs/current status;
- architecture/contracts/state ownership;
- frontend source of truth when UI exists;
- agent/tool safety when tools/connectors exist;
- cost/quota when paid calls or limits exist;
- performance risks when scale can hurt UX;
- product README/handoff quality.

Output must split:

- current accepted baseline;
- next-phase blockers;
- release blockers.

## PRE_RELEASE_PRODUCT_GATE

Use when release/public use is plausible.

Check:

- security/privacy/package boundary;
- auth/storage/billing/integration evidence;
- frontend/source-of-truth and modern web hygiene;
- supply-chain/package claims;
- agent/tool permission and cost boundaries;
- performance/export/portability if relevant.

Release cannot pass without evidence for the surfaces the product actually has.

## PRE_RELEASE_MEDIA_PRODUCT_GATE

Run `PRE_RELEASE_PRODUCT_GATE` plus:

- media pipeline states;
- asset/project integrity;
- creative workflow chain;
- design context extraction;
- render/video/timeline;
- export portability;
- failure/retry/cost approval states.

## DEEP_PRODUCT_AUDIT

Use only when the user expects a serious large-product audit.

Minimum for a large product:

- inspect at least 6 product zones when they exist;
- cite at least 12 concrete evidence points;
- cite at least 2 evidence points per selected high-risk gate;
- classify evidence as `source`, `saved-report`, `runtime`, or `not inspected`;
- reconcile stale prior findings.

If this cannot be met, say `NOT_DEEP_ENOUGH`.
