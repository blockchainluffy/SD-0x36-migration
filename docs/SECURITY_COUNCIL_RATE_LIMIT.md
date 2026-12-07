# Limit proposals to one per address every 24 hours

**Space:** [Shutter DAO 0x36 on snapshot.box](https://snapshot.box/#/eth:0x594EB60b35C4E91A06a5df988e0504f7463cB769)
**Signer:** Security Council Safe `0x3ea731dAF66D6A7980549f90152CD9A761B9c0C0` (5 of 8)

You replace the space's proposal validation on one settings page. The change is saved in
one transaction:

| | Now | New |
|---|---|---|
| Proposal validation | Voting power | **Voting power with cooldown** |
| Proposal threshold | `50000000000000000000000000` (50M) | `50000000000000000000000000` (50M), unchanged |
| Max. proposals | none | `1` |
| Cooldown | none | 1 day (24 hours) |
| ERC-20 Votes strategy (SHU) | included | included, unchanged |
| Whitelist (at 50M each) | included, 9 addresses | included, **8 addresses**: one replaced, one removed (see below) |

After the change, each address can create **one proposal every 24 hours**, counted from
its last proposal. This applies to everyone, including the whitelisted members:

- A proposal that is vetoed or cancelled still counts. Its author must wait 24 hours.
- Editing a proposal before voting starts does not count.
- One author's proposal does not block anyone else.
- Everyone starts fresh when the change is executed.

The same transaction also changes the whitelist from 9 to 8 members. The other seven
members stay:

| Change | Old address | New address |
|---|---|---|
| Replaced | `0x057928bc52bD08e4D7cE24bF47E01cE99E074048` | `0x2222222fe632649BD1Ea279540Ba14528Bb5cDA0` (a Safe) |
| Removed | `0xDffDb9BeeA2aB3151BcBcf37a01EE8726F22ed94` | none |

**You must add both strategies again.** The page cannot change the validation type in
place. When you remove the current validation, its two strategies are removed with it.
If you leave out the whitelist, the whitelisted members can no longer propose. If
you leave out ERC-20 Votes, SHU holders can no longer propose.

The new validation contract is an official Snapshot X deployment
(`0x358e4Ba219CC1e1c7084A14c3a504772acfc40b1`). Nobody can change its code or its rules.
We tested this change on a copy of the live space. These steps were rehearsed on
testnet.snapshot.box on 18 November 2026.

## First signer: create the transaction

1. On [app.safe.global](https://app.safe.global), open the Security Council Safe and
   click **WalletConnect**.
2. On [snapshot.box](https://snapshot.box/#/eth:0x594EB60b35C4E91A06a5df988e0504f7463cB769),
   click **Connect wallet** and choose **WalletConnect**. Paste the link into the Safe.
   Check that the top right shows `0x3ea7…c0C0`, not your own wallet.
3. Go to **Settings** and then **Proposal**. The page shows **Voting power
   (50000000000000000000000000)** with the strategies **ERC-20 Votes (EIP-5805)** and
   **Whitelist (9 addresses)**. If it shows anything else, stop and report it in the
   Council channel.

   ![Current proposal settings](images/rate-limit-step3-current.png)

   *Check the boxes: the Safe address at the top right, "Voting power" with 50M, and the
   two strategies. The bin icon is the one you click in step 4.*
4. Click the bin icon on **Voting power**. The validation and its strategies disappear,
   and buttons for the available validations appear. The red text "Proposal validation
   strategy is required" at the bottom is expected until step 5.

   ![Choose the new validation](images/rate-limit-step4-choose.png)
5. Click **Voting power with cooldown**. Fill in the three fields, then click **Confirm**:

   | Field | Value |
   |---|---|
   | Proposal threshold | `50000000000000000000000000` |
   | Max. proposals | `1` |
   | Cooldown | `1` days, `0` hours, `0` minutes |

   ![Threshold, max. proposals and cooldown](images/rate-limit-step5-cooldown.png)

   *Check that the threshold has 26 digits: 5 followed by 25 zeros.*

6. Under **Included strategies**, the list is empty. Add the two strategies in this
   order: **ERC-20 Votes first, then Whitelist**. The order is part of the transaction
   that the other signers check, so a different order fails their check.

   Scroll down to **Available** and click **ERC-20 Votes (EIP-5805)**. Do not pick
   **ERC-20 Votes Comp (EIP-5805)**.

   ![Available strategies](images/rate-limit-step6-strategies.png)

   Fill in the fields exactly as below, including upper and lower case, then click
   **Confirm**:

   | Field | Value |
   |---|---|
   | Token address | `0xe485E2f1bab389C08721B291f6b59780feC83Fd7` |
   | Decimals | `18` |
   | Symbol | `SHU` |

   ![ERC-20 Votes settings](images/rate-limit-step6-erc20.png)

   *The token address field is cut off on screen. Check that it starts with `0xe485E2f1`
   and ends with `C83Fd7`.*

7. Under **Available**, click **Whitelist**. Paste the text below into **Whitelist**
   exactly as it is, set **Symbol** to `SHU`, then click **Confirm**. Copy the text
   instead of typing it: the upper and lower case of each address is part of the check.

   ```
   0xffFA76e332cA7afaae3931cb5d513B7fd681C4CF:50000000000000000000000000
   0xe52C39327FF7576bAEc3DBFeF0787bd62dB6d726:50000000000000000000000000
   0x61C2dAE896f93e5f0f10425914CE7868eE8A0e44:50000000000000000000000000
   0x06c2c4dB3776D500636DE63e4F109386dCBa6Ae2:50000000000000000000000000
   0x1F3D3A7A9c548bE39539b39D7400302753E20591:50000000000000000000000000
   0x2222222fe632649BD1Ea279540Ba14528Bb5cDA0:50000000000000000000000000
   0x302a65C78da31B9ec333c62B90d35D2e70fb3f4E:50000000000000000000000000
   0x0f853a4c50763e0553Ac44E2546C0178B417c0Ba:50000000000000000000000000
   ```

   ![Whitelist settings](images/rate-limit-step7-whitelist.png)

   *The field shows only the first two lines. Scroll inside it to check all eight.*

8. The page should now show:

   - **Voting power with cooldown (50000000000000000000000000, max. 1, 1d cooldown)**.
     The page may cut this text off after "max.". The Safe check below confirms the
     full values.
   - **ERC-20 Votes (EIP-5805)** with `0xe485…3Fd7` and `18`, listed first
   - **Whitelist (8 addresses)**, listed second

   ![Ready to save](images/rate-limit-step8-save.png)

   *ERC-20 Votes must be listed above Whitelist. If the order is different, click
   **Reset** and start again from step 4.*

   Click **Save**. If something looks wrong, click **Reset** and start again from step 4.
   The page waits a few seconds while it builds the whitelist and uploads the metadata.
9. In the Safe, do the full check in "Check before signing" below, then sign it and
   tell the other signers.

## Other signers

Open the Safe, go to **Transactions** and then **Queue**. Do the full check below, then
sign. The 5th signer does the same check again before clicking **Execute**.

## Check before signing

**Every signer checks every field, including the first signer.** Checking only the
fields we want to change is not enough. The transaction could also change other settings
next to the legitimate ones.

Every value in this transaction is known in advance. Open the transaction in the Safe
and compare its transaction data with the values below. If the first signer follows the
steps above exactly, they match exactly. **If any value differs, do not sign** (see
"If a check fails").

### 1. The call

| | Expected |
|---|---|
| To | `0x594EB60b35C4E91A06a5df988e0504f7463cB769` (the space) |
| Value | `0` |
| Method | `updateSettings` |
| Operation | Call (not delegatecall) |

### 2. Every field of `updateSettings`

The method takes one input with 12 fields, in this order:

| # | Field | Expected value | Meaning |
|---|---|---|---|
| 1 | `minVotingDuration` | `4073564593` | no change |
| 2 | `maxVotingDuration` | `4073564593` | no change |
| 3 | `votingDelay` | `4073564593` | no change |
| 4 | `metadataURI` | `ipfs://bafkreiaxytl64q7ohgzc4ycp7ecvc2gzjkf6y24tfasdz4jqrre7uuxqn4` | the space's current profile, re-uploaded unchanged |
| 5 | `daoURI` | `No update` | no change |
| 6 | `proposalValidationStrategy` | address `0x358e4Ba219CC1e1c7084A14c3a504772acfc40b1` and the params below | the new rules |
| 7 | `proposalValidationStrategyMetadataURI` | `ipfs://bafkreihpqghvsxpiklaaqxdcdh7yb4sbnxpiyegg4xv6phhxpdwkp27g6e` | the strategy details, with the new 8-member whitelist |
| 8 | `authenticatorsToAdd` | `[]` (empty) | no change |
| 9 | `authenticatorsToRemove` | `[]` (empty) | no change |
| 10 | `votingStrategiesToAdd` | `[]` (empty) | no change |
| 11 | `votingStrategyMetadataURIsToAdd` | `[]` (empty) | no change |
| 12 | `votingStrategiesToRemove` | `[]` (empty) | no change |

`4073564593` and `No update` are the values the space contract reads as "leave this
setting as it is".

Fields 4 and 7 are links to files that snapshot.box uploads when you click **Save**. It
builds the same files every time, so with the steps above both links are exactly the
links in the table. Field 4 is the link the space uses today. Field 7 is new, because
the whitelist file inside it now has the new members. A different link means a different
file, for example a changed space profile or a different whitelist.

The params of field 6, split into lines of 64 characters, must be exactly:

```
0000000000000000000000000000000000000000000000000000000000015180   cooldown: 86400 seconds (24 hours)
0000000000000000000000000000000000000000000000000000000000000001   max. proposals: 1
000000000000000000000000000000000000000000295be96e64066972000000   threshold: 50M SHU
0000000000000000000000000000000000000000000000000000000000000080
0000000000000000000000000000000000000000000000000000000000000002   2 strategies
0000000000000000000000000000000000000000000000000000000000000040
00000000000000000000000000000000000000000000000000000000000000c0
0000000000000000000000002c8631584474e750cedf2fb6a904f2e84777aefe   strategy 1: ERC-20 Votes
0000000000000000000000000000000000000000000000000000000000000040
0000000000000000000000000000000000000000000000000000000000000014
e485e2f1bab389c08721b291f6b59780fec83fd7000000000000000000000000   its token: SHU
00000000000000000000000034f0afff5a739bbf3e285615f50e40ddaaf2a829   strategy 2: Whitelist
0000000000000000000000000000000000000000000000000000000000000040
0000000000000000000000000000000000000000000000000000000000000020
53526d770f0f94df0f66e211c425e22edad6aa5b623e44fa6ddfedb59b5b9234   its list: the 8 members at 50M
```

The Safe shows the params as one long string starting with `0x`. Remove the `0x` and
compare it 64 characters at a time with the lines above. The text after each line is an
explanation, not part of the value.

### If a check fails

1. **Do not sign.** If you already started signing, reject the signature request in
   your wallet.
2. Post in the Council channel which field differs and what you see.
3. The first signer redoes steps 4 to 8 on snapshot.box, which queues a new transaction
   with the **same nonce** in the Safe.
4. Everyone checks the new transaction from the start and signs only that one.

The wrong transaction never needs to be rejected separately. The Safe executes only one
transaction per nonce, so once the new one is executed, the wrong one can never run.

The expected values are valid as long as nobody changes the space's profile or proposal
settings before this transaction is executed. If someone does, the links in fields 4
and 7 change, and this guide must be updated first.

## After execution

Open the space settings again. **Proposal** must show **Voting power with cooldown
(50000000000000000000000000, max. 1, 1d cooldown)**, **ERC-20 Votes (EIP-5805)** and
**Whitelist (8 addresses)**. Ask one whitelisted member to create a proposal, to confirm
that proposing still works. If possible, ask the new member's Safe
(`0x2222222fe632649BD1Ea279540Ba14528Bb5cDA0`) to do it, which also confirms that the
whitelist change worked.
