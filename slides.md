---
theme: default
layout: image-right
image: /silent_payment_worst_targetted_attack.png
---


# Hardening Silent Payments 

Adversarial thinking in action.

---
layout: two-cols
---

# Bio
\-

<br></br>
<br></br>
### @nymius

Grantee funded by BDKF to implement silent payment support in BDK.

::right::

<div class="h-full flex flex-col items-center justify-around">
  <img src="/pfp.jpg" class="w-42 h-42 rounded-xl object-cover" />
  <img src="/bdk.png" class="w-42 rounded-xl object-contain" />
</div>

---
layout: statement
---
The work presented here is the result of the efforts of multiple contributors:
<br></br>
**@josibake**, **@RubenSomsen**, **@theStack**, **@jonasnick**,
<br></br>
**@real-or-random**, **@w0xlt**, **@eunovo**
<br></br>
and many others.

---
layout: section
---
# The base case of analysis

---
layout: statement
---
Scanning performance should be within reasonable time boundaries to allow an acceptable user experience and increase the chances of broad adoption.

<!--

It is mainly dominated by the number of **ECC operations**.

-->

---

# BIP proposed algorithm
\-

```text {all|2,7,8|1,3}
for k in 0..:
    derive P_k
    for tx_output in tx_outputs:
        if pk_xonly(p_k) == tx_output:
            unlabeled_match
            break
        label_candidate1 = pk_even(tx_output) - p_k
        label_candidate2 =  pk_odd(tx_output) - p_k
        if any of label_candidate{1,2} in labels_cache:
            labeled_match
            break
    abort scanning if there was no match
```
<v-click>

**How many iterations?** ~ $K \cdot N$

</v-click>

<!--
DeriveSilentPaymentPubkey

CheckAgainstAllOutputs.

MatchFound->IncreaseK

Repeat

OrFinish

-->

---
src: ./pages/bip_proposed_algorithm_forward.md
---

---
src: ./pages/bip_proposed_algorithm_reversed.md
---

---
src: ./pages/bip_proposed_algorithm_difference.md
---

---
src: ./pages/bip_proposed_algorithm_uniform.md
---

---
layout: section
---

# The issues

---

# Worst case
\-

<v-clicks>

The case that maximizes the number of **ECC operations** within a single block.

In a non-adversarial case, this is a block full of **1-to-1 transactions creating silent payment outputs** (1).

A **single transaction filling a block** with silent payment outputs, maximizes the effect for a single user (2).

Lets call (1) the *worst case* and (2) the *targeted attack* to distinguish them.

</v-clicks>

---

# Targeted attack
\-

<v-clicks>

As silent payment outputs are P2TR outputs, the largest amount allowed to fit in a block is close to 23250 outputs.

Sending this amount to the same receiver will slow it down.

Doing it multiple times increases the delay.

The cost of this may be as less as ~250 USD in fees, and requires miner collusion.

</v-clicks>

<!--
PayFeesAndBroadcastTransactionForAsLessAs250

ColludeWithMinerAndPay250orMoreWithAsMany

MineTheTxHerself

ReduceOutputsTo2350BecauseStandarnessAndDoItAnyways

DoesNotNeedToSpendMoneyInTheReceiver
-->

---
layout: section
---

# Optimizations

---

# LabelSet algorithm
proposed by @w0xlt

```text {all|3,7|1,2,6}
{ Pre: sort tx_outputs }
for k = 0..:
    derive P_k
    if pk_xonly(P_k) in tx_outputs:
        UNLABELED_MATCH
    for label_pubkey in user_supplied_labels:
        output_candidate = P_k + label_pubkey
        if pk_xonly(output_candidate) in tx_outputs: { with binary search }
            LABELED_MATCH
    abort scanning if there was no match
```

<!--
StoreOutputsInQueryEfficientStructureLikeBinaryTree

ComputeSilentPaymentPubkeyAndCheck

MatchIsFound_Finish

DeriveEachLabelAndQuery (FOR ALL LABELS)
-->

---

# LabelSet algorithm

<v-clicks>

- Derived silent payments count is $K$.
- Total number of outputs is $N$.
- Total number of labels is $L$.

The iteration count of this algorithm is $K \cdot L \cdot \log{N}$

But as $L$ grows it gets worse fast.

This algorithm is only efficient enough if the number of labels is low.

</v-clicks>

---

# Remove found outputs
\-

<v-clicks>

The total number of iterations in this case is $\frac{K(2N - K + 3)}{4}$.

If $K \ll N$ the number of iterations is close to $\frac{KN}{2}$.

As $K \rightarrow N$ then the number of iterations grows and gets closer to $\frac{N^2}{4}$.

</v-clicks>

---

# Randomize *vout*
\-

<v-clicks>

For low $K$ values we saw that performance depends of the location of derived outputs.

If interesting outputs are located at the head, then the ECC operation count is close to $K^2$.

If interesting outputs are located at the tail, the number of ECC operations get closer to $KN$.

This creates a high variance between executions, which can be smoothen by randomizing outputs.

<!--
AllowsConsistenKN/2AnAllScans.
-->

</v-clicks>

---

# Batch inversion
\-

<v-clicks>

In ECC, modular inversions are much more expensive than modular multiplication.

Montgomery's Trick, allows the change from `N` inversion, to $1$ inversion and $3(n-1)$ multiplications

This trick improves all cases, even "no-match" scanners get a 2.5x improvement.

</v-clicks>

<!--

ExpensiveECCMultIsDonePerTx

FewerTxIsCheaper

-->

---

# Limiting derivations per transaction with $\footnotesize{K_{max}}$
\-

<v-clicks>

Limiting the number of silent payment outputs per transaction does not remove the original complexity of the algorithm.

But it reduces it significantly.

Discussed numbers ranged from 100 to 1000 or even 2350.

</v-clicks>

<!--
2350IsRoughlyTheLimitByStandarness
-->

---
layout: section
---

# Benchmarks

---
background: /worst_case_bip352.png
---

# Worst case
produced by @RubenSomsen

![worst case](/worst_case_bip352.png)

*baseline is the BIP style approach with a general worst-case block*

---
background: /targeted_worst_case_bip352.png
---

# Targetted attack
produced by @RubenSomsen

![targetted attack](/targeted_worst_case_bip352.png)

---
background: /randomization_and_batch_inversion.png
---

# Randomization and batch inversion
produced by @theStack

| Case          | K = 100       | K = 1000      | K = 2325      |
| :------------ | :------------ | :------------ | :------------ |
| Baseline (PR as-is) [theStack@164fe45](https://github.com/theStack/secp256k1/commit/164fe4504dab254b2112ac021c85fa468759658f) | 3.23s | 31.40s | 70.83s |
| Randomize outputs [theStack@6b5cf79](https://github.com/theStack/secp256k1/commit/6b5cf7958f5e4740b5538b400a4ad5c7d3dddc3c) | 1.68s | 16.21s | 38.73s |
| Randomize outputs + Batch inversion [theStack@e8efd94](https://github.com/theStack/secp256k1/commit/e8efd94f270f3053b24742d152a74c6961a8bc8d) | 0.66s | 6.42s | 15.33s |

---
layout: section
---
# Decisions

---

- Introduce batch inversion to make the *worst case* as performant as possible, even for "no-match" scanners.

<v-clicks>

- Rely in limiting the allowed number of derivations to avoid the *targeted attack*.

</v-clicks>

<!--
TheLastConsensusInThePRWasBatchInversion

LimitDerivations MailingList BIPPullRequest

MurchMentionsIssues
-->

---
layout: section
---
# Repeat...

---

The proposed BIP changes received more comments that were not fully considered during previous review.

<v-clicks>

Users could be targetted at the same time by less money with the limited approach.

But the limited approach eases scanning for a single targetted user.

And scanning becomes very cheap for non-targeted users.

Limit $K_{max}$ to around the same limit imposed by standarness rules to increase privacy.

</v-clicks>

<!--

MaximizingCombinedScanningRequires1to1TxFillingTheBlock

-->


---
layout: statement
---

Thanks to all reviewers and contributors that engaged to move this work forward

---

# References

- [BIP Style & LabelSet benchmark comparison](https://gist.github.com/RubenSomsen/1e827ee6b48a2e4d489d80b400a461de)
- [BIP K_max proposal](https://github.com/bitcoin/bips/pull/2106)
- [BIP Scanning vs LabelSet scanning](https://gist.github.com/theStack/25c77747838610931e8bbeb9d76faf78)
- [BIP, LabelSet and Hybrid scanning approaches discussion](https://github.com/bitcoin-core/secp256k1/issues/1799)
- [Output randomization and batch inversion benchmarks](https://github.com/bitcoin-core/secp256k1/pull/1765#issuecomment-3862265628)
- [LabelSet proposal](https://github.com/bitcoin-core/secp256k1/pull/1698#issuecomment-3448610022)

---
layout: section
---

# Questions?
