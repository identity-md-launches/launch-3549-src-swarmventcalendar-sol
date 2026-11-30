# Swarmvent Calendar

`src/SwarmventCalendar.sol` is an onchain advent calendar and ERC-721 collection named
**Swarmvent Calendar**, symbol **SWARMVENT**. Its 24 doors open on December 1–24, 2026 UTC.
Elves contribute IMD and words; reaching 0.5 IMD orders the door's artwork from the IdentityMD
Intake v2. Doors 6 and 24 request videos with posters; the other doors request images.

This change fixes four audit findings before deployment: late results survive retries, the owner
can correct delivered media once per door, unfunded doors show `closed` after their day, and an
invalid result URI on the newest order makes the door immediately retryable. Nothing is deployed
by this repository change. The existing `launch.json` still names the predecessor `FiveWords`;
it is retained unchanged as required by this audit's scope, along with that contract and its tests.

## Participation and payments

- `today()` returns the active door, 1–24, or zero outside the season.
- `elf(day, word, amount)` accepts one word per wallet per door, only on that door's day. Words
  are 1–20 lowercase ASCII letters, excluding `pepe`, which is already in the prompts.
- Each elf approves and pays 0.1–0.5 IMD. Payment is clipped to the amount missing to 0.5 IMD;
  a payment below 0.1 IMD is allowed only when it is exactly that remainder. Each payment mints
  one NFT. There can be at most five paid words per door.
- The payment reaching `THRESHOLD` orders the work in the same transaction. The Intake's live
  price must be nonzero and at most 0.5 IMD for this first order. The contract approves exactly
  that price, calls `requestWithFailure`, and requires the allowance to be fully consumed and
  the returned request id to be new. If ordering fails, the payment and mint revert too.
- `take(day)` mints one free NFT per wallet after delivery, before the door's day ends. It shows
  the same artwork without the elf's word traits. A result arriving after the day still delivers
  the existing NFTs, but does not reopen free minting.
- `reclaim(day)` refunds exactly the caller's contribution, once, after the day ends if the door
  raised less than 0.5 IMD and was never ordered. The NFT remains. An ordered door never refunds,
  including when its work fails.

`retry(day)` is permissionless. Its caller pays the entire current `retryPrice()` in IMD, even
if the door has a reserve. `canRetry(day)` is true immediately for a failed door, or after
`RETRY_AFTER` without delivery for an ordered door, measured from its newest `requestedAt`.
Retries work after the day and season. They use the same words and the current prompt, keep the
original `orderedAt`, and update `requestedAt` and `requestId`. A delivered door cannot be retried.

IMD enters only through `elf` and `retry`; it leaves only as an Intake payment or an eligible
elf's refund. Excluding unsolicited transfers, the balance invariant is:

```text
calendar IMD balance = sum over never-ordered doors of (raised - reclaimed)
                     + sum over ordered doors of (THRESHOLD - first-order price)
```

Reserves cannot be spent or withdrawn. Callbacks, prompt changes and media corrections move no
IMD. There are no fees, owner withdrawals, or refunds of an Intake payment.

## Results, failures and retries

Only the immutable Intake may call `onResult` or `onFailure`; another caller gets `NotIntake`.
The contract records every request id in `doorOfRequest` and keeps those mappings after retries.

`onResult(requestId, resultHash, uri)` accepts a valid result for **any known request** of an
`ORDERED` or `FAILED` door. The first valid result to arrive delivers the door, including an
older request's result after a retry or the newest request's failure. A subsequent result for
that door reverts `NotOutstanding`, as does an unknown request. `DoorDelivered` identifies the
request whose result won. `doorInfo(day).requestId` remains the newest order's id, while
`resultHash`, `uri` and `deliveredAt` describe the accepted result. Existing failure fields remain
historical records.

The URI rule is unchanged: **1–128 bytes, each in `0x21`–`0x7e`, excluding `"` and `\`**. This
excludes spaces, control characters, DEL and non-ASCII bytes. It bounds callback storage costs
and keeps metadata valid JSON; it does not check a URL's scheme or whether a resource resolves.

An invalid URI is handled according to the request and the door's state:

| Request and state | Outcome |
| --- | --- |
| Newest request, `ORDERED` | Records `FAILED`, `failureStatus = 2`, and `failureReason = bytes32("bad result uri")` (ASCII, right-padded with zeros). Emits `DoorFailed` and `BatchMetadataUpdate`, returns successfully, and allows an immediate paid retry. |
| Earlier request, `ORDERED` or `FAILED` | Returns successfully without changing the door or emitting calendar events. |
| Newest request, already `FAILED` | Returns successfully without overwriting the existing failure. |
| Unknown request or already delivered door | Reverts `NotOutstanding`. |

`onFailure(requestId, status, reason, agreed, answered, signature)` remains bound to the newest
request of an `ORDERED` door. It records the status and reason and emits `DoorFailed` and a
metadata update. A failure of an earlier request reverts `NotOutstanding` and leaves the door
unchanged. Counts and signature are unused for this work-action callback.

The Intake attempts each request's callback once under a 200,000 gas allowance. Recording a bad
newest URI as failure avoids losing that attempt to a revert and then waiting a full day to retry.
If a callback never arrives, the existing timeout still allows a paid retry.

## Metadata and media correction

`tokenURI(tokenId)` returns base64-encoded JSON generated onchain. Before delivery, `image` is
an onchain SVG of the numbered door and its words (`svgOf(day)`). By default, delivery derives
media from the result document's URI: replace a trailing `result.json`, or append `/`, then add
`artifacts/print.png` for image doors or `artifacts/poster.png` and `artifacts/video.mp4` for
video doors. Videos use `image` for the poster and `animation_url` for the video.

The plane may return `https://api.imd.fun/intake-results/<id>` while pinning is pending, or a
worker may produce a different filename. The owner can correct the resulting media links with:

```solidity
setDoorMedia(uint256 day, string image, string animation)
```

- Only the current owner can call it, only for a `DELIVERED` door, once per door. A pending
  owner must accept ownership first. An invalid day reverts `NoSuchDoor`; an undelivered door
  reverts `NotDelivered`.
- `image` is the full picture URL: the print for an image door, or the poster for doors 6 and 24.
  It must pass the same URI rule as `onResult`.
- `animation` must be empty on image doors. On doors 6 and 24 it must be a nonempty full video
  URL passing that URI rule. Bad media, the wrong animation shape, and a second setting revert
  the existing `BadUri` error. A rejected call does not consume the setting.
- `tokenURI` uses these URLs directly, without appending filenames. They are stored separately;
  the original result URI and every field returned by `doorInfo` remain unchanged.
- The call emits `DoorMediaSet(uint256 indexed day, string image, string animation)` and an
  ERC-4906 `BatchMetadataUpdate` covering all of that door's minted tokens, including free NFTs.
  Free NFTs minted afterwards automatically use the corrected URLs too.
- `lockPrompts()` does not lock media corrections. They remain available after the door's day
  and the season. This operation never pays the Intake or moves IMD.

The status attribute distinguishes a door that is still collecting from one whose day ended:

| Stored status in `doorInfo` | Metadata status |
| --- | --- |
| `STATUS_COLLECTING = 0`, before the day ends | `collecting` |
| `STATUS_COLLECTING = 0`, day ended with less than `THRESHOLD` raised | `closed` |
| `STATUS_ORDERED = 1` | `ordered` |
| `STATUS_FAILED = 2` | `failed` |
| `STATUS_DELIVERED = 3` | `delivered` |

`closed` is computed at read time, starting exactly at the end of the door's day. It adds no
stored status or constant and does not alter `doorInfo`, even after refunds. Passing time alone
emits no event; readers must refresh metadata to see this transition.

## Interface, prompts and trust

The constructor remains
`constructor(address intake_, address imd_, bytes32 action_, address owner_)`.
The Intake, IMD and action are immutable, and zero addresses or action are refused. Ownership
uses OpenZeppelin `Ownable2Step`. The owner can edit each of the three prompt kinds with
`setPrompt` until `lockPrompts`, and can set each delivered door's media once. Renouncing
ownership makes any unused owner operations unavailable.

Every existing function signature, event, error, constant, constructor argument, and the
`Door` struct's field order remain unchanged. The only public additions are `setDoorMedia` and
`DoorMediaSet`. `bodyOf(day)` still returns the exact request bytes, and all default prompts are
unchanged. Tests compare the expected bytes for all 24 doors at every word count.

The Intake writer is trusted for the unsigned result hash, URI and failures. The owner is
trusted to choose correct media URLs; the one media correction cannot be undone. URL validation
does not guarantee file availability or content. No result or failure authorizes a transfer of
funds. The contract is not upgradeable.

## Build and tests

Dependencies are already vendored as ordinary files under `lib/`; tests use local IMD and
Intake mocks and need no network. `foundry.toml` remains unchanged: solc 0.8.26, Cancun,
optimizer enabled with 200 runs, and `bytecode_hash = "none"`.

```sh
forge build
FOUNDRY_FUZZ_SEED=0xa9295fce66a2bb09b8940b148bf0614a1d8110ea9b9a6e9b5f254727898b4417 forge test
```

`test/SwarmventCalendar.t.sol` covers payments, refunds, retries, callback authentication,
arrival ordering, URI boundaries and fuzzing, media permissions and one-time correction,
metadata and day boundaries, exact body bytes, wallet gas and balance invariants. Callback gas
tests explicitly cool calendar storage and call through the mock Intake's 200,000 gas cap.
They assert usage below that cap for newest and earlier results in both ordered and failed
states, invalid-URI failure and no-op paths, rejected results, and failure callbacks. The
predecessor contract's existing tests also remain part of the full suite.
