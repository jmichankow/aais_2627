# Lesson 9 — Strategies in Cryptocurrency Markets

In this lecture we will talk about strategies specific to the crypto market. The first half **defines the instruments** (coins, stablecoins, tokens), explains staking and the way the market is structured, and compares the risk and return of crypto to equities. The second half covers the **strategies that are specific to this market**, several of which have no direct equivalent in equities or bonds. Most crypto strategies are familiar strategies from earlier lessons (momentum, carry, arbitrage) applied to a new asset with unusual mechanics and different dynamics, plus a few that exist only because of how the market is built.

Primary reading: See López de Prado, *Advances in Financial Machine Learning* (for the backtesting discipline in Section 7, which applies unchanged) and Ilmanen, *Expected Returns* (for the carry and momentum concepts that Sections 6 and 7 reuse).

Supplementary reading:
- Makarov and Schoar (2020), "Trading and Arbitrage in Cryptocurrency Markets" (*Journal of Financial Economics*) — the reference for market structure and cross-exchange arbitrage, Sections 5 and 7.
- Liu and Tsyvinski (2021), "Risks and Returns of Cryptocurrency" (*Review of Financial Studies*) — the reference for the risk/return comparison and for crypto momentum.
- Liu, Tsyvinski, and Wu (2022), "Common Risk Factors in Cryptocurrency" (*Journal of Finance*) — the cross-sectional factor evidence.
- Harvey, Ramachandran, and Santoro (2021), *DeFi and the Future of Finance* — a short, readable treatment of staking, liquidity provision, and yield.

---

## 1. What a cryptocurrency is, as an asset

A cryptocurrency is a **digital token whose ownership is recorded on a blockchain, a shared ledger maintained by a network** of computers rather than by a single institution. For the purposes of this course the technology matters only where it changes the investment properties, so the treatment here is deliberately about the asset, not the cryptography.

The defining feature for valuation is that **most crypto tokens produce no cash flow**. A stock has earnings, a bond has coupons, a property has rent. A unit of Bitcoin has none of these. This **removes the entire valuation toolkit** from Lesson 2: there is no intrinsic value from discounted cash flows, no P/E ratio, no dividend. The value rests on supply and demand for the token itself, which is why prices are far more sensitive to sentiment (Lesson 7) and flows than equity prices are. Some tokens do have cash-flow-like features (a staking yield, a share of protocol fees), and for those a valuation can be attempted, but the largest assets by market value are held mainly as a bet on future adoption and scarcity.

A second feature is fixed or rule-based supply. **Bitcoin's supply is capped by its protocol at 21 million units and grows on a fixed, slowing schedule**. This is the basis for the **"digital gold" and inflation-hedge argument** (revisited against the evidence in Section 6). It is a claim about the supply side only, and says nothing about whether demand will be there.

### Problem with valuation

**Valuing crypto is hard** because most tokens pay you nothing. You can value a stock from its expected profits and a bond from its interest payments, but a Bitcoin pays no income, so the standard methods do not work. The alternatives are weaker. Some people **value it from its fixed supply, some from how much the network is used** (for example the number of active users or the amount moved on the chain), and some just compare it to gold. None of these is based on money the asset will pay out, so each is really a guess about future demand rather than a measure of true worth. **The price ends up resting mostly on what the next buyer is willing to pay**, which is why it moves so much with mood and money flows, and why two sensible analysts can reach values that differ many times over. A few tokens do pay something, such as a **staking yield or a cut of fees**, and those can be valued in a more normal way. But even then the payment is in a token whose price swings a lot and depends on people continuing to use the network, so the estimate is still very uncertain.

---

## 2. The main asset types

The market is not one asset. Three categories with different risk properties.

**Native coins** are the tokens of a blockchain's own network: Bitcoin (BTC) on the Bitcoin network, Ether (ETH) on Ethereum. These are the largest and most liquid, and they are the closest thing to a market benchmark. BTC and ETH together are a large share of total crypto market value, so a "crypto" position is in practice dominated by these two.

**Tokens** are assets issued on top of an existing blockchain (most often Ethereum) rather than having their own network. They range from **tokens that carry a claim on a protocol's fees, to governance tokens that confer a vote, to tokens with no function at all**. As a group they are smaller, less liquid, and more volatile than the native coins, and many go to zero.

**Stablecoins** are tokens designed to hold a fixed value, almost always one US dollar. They are the settlement layer of the market: **most trading is quoted against a stablecoin rather than against actual dollars, because moving real dollars in and out of the banking system is slow and crypto trades continuously**. More below.

---

## 3. Stablecoins

A stablecoin promises that one token is always worth one dollar. How credible that promise is depends entirely on what backs it, and there are three designs.

**Fiat-collateralised stablecoins** hold reserves of real dollars and short-term dollar assets, one dollar of reserve for each token issued (USDT/Tether and USDC are the large examples). The peg holds as long as the issuer actually holds the reserves and will redeem tokens for dollars on demand. The risk is therefore a claim on the issuer: if the reserves are not what is claimed, or the issuer cannot redeem, the peg breaks. This is a counterparty and disclosure problem, not a market problem. USDC briefly traded below a dollar in March 2023 when part of its reserves sat in a bank that failed, which shows the peg is only as strong as the reserve's weakest asset.

**Crypto-collateralised stablecoins** are backed by other crypto, held in excess (for example 150 dollars of crypto locked to issue 100 dollars of stablecoin). The over-collateralisation absorbs the backing asset's volatility. If the collateral falls in value toward the amount issued, it is sold automatically to defend the peg, which can force selling in exactly the conditions when everything is already falling. Examples are DAI and USDS.

**Algorithmic stablecoins** hold little or no collateral and try to hold the peg through a rule that expands and contracts a paired token. This design has repeatedly failed. The **Terra/UST collapse** in May 2022 is the standard case study: once confidence went, the mechanism that was supposed to defend the peg accelerated the fall instead, and roughly forty billion dollars of value was destroyed in days. The teaching point is that a stablecoin is only as stable as its backing, and a peg maintained by confidence alone is a run waiting to happen. One of the remaining functioning coins is USDe (Ethena).

For a strategy, the practical consequence is that holding a stablecoin is not the same as holding cash. It carries a small, usually invisible risk of a sudden de-peg, and any strategy that treats stablecoins as the risk-free leg (Section 7) has to price that in.

---

## 4. Staking and yield

**Staking is the mechanism by which many blockchains secure themselves**, and it is also the closest thing crypto has to a coupon. Understanding what the yield actually is matters, because it is **routinely misrepresented as free income**.

A **blockchain has to decide whose version of the ledger is authoritative**. Networks using proof of stake (Ethereum since 2022, and most newer chains) require participants (validators) to lock up, or stake, a quantity of the network's token as a deposit. **Stakers are chosen to validate transactions in proportion to their stake, and are paid a reward for doing so honestly**. If they misbehave, part of their stake is destroyed. Staking is therefore lending your capital to the network's security in exchange for a yield.

**The yield has two sources: new tokens issued by the protocol, and a share of the transaction fees paid by users.** The important qualification is that the yield is paid in the token itself. A 4% staking yield means 4% more tokens, not 4% more dollars. If the token falls 50% over the year, the staker is down heavily in dollar terms despite the yield. The correct way to read a staking yield is:

    real token yield ≈ staking yield − token issuance rate

because if the protocol issues new tokens to everyone, a staker's share only grows relative to non-stakers; the issuance itself dilutes all holders. **Once denominated in dollars and adjusted for the token's own price risk, the staking yield is not a safe return**. It is compensation for locking capital in a volatile asset and taking on the network's operational and slashing risk.

Two elaborations that add yield and risk. **Liquid staking** issues a tradeable receipt token (for example stETH) for staked capital, so the capital can be used elsewhere while still earning the staking yield; the receipt can trade away from the value of the underlying stake, adding a de-peg-like risk. **Restaking** reuses the same staked capital to secure additional services for extra yield, stacking more risk onto the same collateral. Both are ways of increasing yield by increasing leverage and complexity, and both should be read that way.

---

## 5. Market structure

The way this market is built creates several of the strategies in Section 7, so the structure is worth stating explicitly.

Trading happens in two venues. **Centralised exchanges** (CEXs, such as Binance or Coinbase) are companies that run an order book and hold customers' assets, like a broker and exchange combined. **Decentralised exchanges** (DEXs) are programs running on a blockchain that let users trade directly without an intermediary holding their assets. On a CEX you trade against other users' orders; on the common DEX design (an automated market maker, Section 7) you trade against a pool of assets at a price set by a formula.

Four structural features distinguish this market from equities.

**It trades continuously**, 24 hours a day, every day, with no official open, close, or circuit breaker. There is no exchange-level halt to stop a crash, which is one reason drawdowns are fast and deep.

**It is fragmented across many exchanges** with no consolidated tape and no best-execution rule. The **same coin can trade at different** prices on different venues at the same moment, which is the basis for cross-exchange arbitrage. Makarov and Schoar document price gaps that were large and persistent, especially across countries, because moving capital between venues is slow and sometimes restricted.

The **dominant instrument for speculation is the perpetual future** ("perp"), a futures contract with no expiry date. To keep the perp's price near the spot price without a settlement date, the two sides exchange a periodic funding payment: when the perp trades above spot, **holders of long positions pay holders of short positions, and the reverse** when it trades below. This funding rate is central to the carry strategy in Section 7 and has no equivalent in equity markets.

Settlement is on-chain and largely irreversible. **Once a transaction is confirmed, it cannot be undone, so an error or a theft is usually permanent**. Custody (who holds the private key that controls the coins) is therefore a first-order risk, more in Section 8.

---

## 6. Crypto versus equities: risk and return

The honest summary is that crypto can deliver high average returns with much higher risk, and the risk is of a kind that standard summary statistics understate.

**Volatility.** Bitcoin's annualised volatility has historically run several times that of a broad equity index (very roughly on the order of 60–80% for BTC against 15–20% for the S&P 500, varying by period). Smaller tokens are more volatile still. Any position sizing carried over from equities without rescaling will be far too large.

**Drawdowns.** Bitcoin has fallen roughly 80% from a peak on several separate occasions, and many smaller tokens have gone to zero permanently. A drawdown of this size is not a bad year to be waited out; it is a different risk regime, and it is why the maximum-drawdown metric from Lesson 8 matters more here than the Sharpe ratio.

**Distribution shape.** Crypto returns are far from normal: **heavy tails and strong negative skew**, meaning crashes are larger and more frequent than a normal distribution predicts. The Sharpe ratio, which uses volatility as if returns were normal, therefore flatters crypto, and the risk-adjusted metrics that account for downside and drawdown (Sortino, Calmar, from Lesson 8) give a more honest picture.

**Correlation to equities.** Crypto was close to uncorrelated with equities in its early years, which supported a diversification argument. Since around 2020, and especially in risk-off episodes, the correlation has risen and turned positive, so crypto has behaved more like a high-beta risk asset and less like an independent one. As with the correlations in Lesson 4, this correlation is not a fixed number; it rises in exactly the stress periods when diversification is most wanted.

**The inflation-hedge claim.** Bitcoin's fixed supply is used to argue it is "digital gold" and an inflation hedge. The evidence (Liu and Tsyvinski, and the 2021–2022 inflation episode) does not support this: through the highest inflation in decades, crypto fell hard alongside other risk assets. Its price is driven by risk appetite and liquidity, not by the price level, and it should be classified with risk assets rather than with the real assets of Lesson 4.

In task 1 you will compute these numbers themselves rather than take the magnitudes above on trust, since they depend on the sample period.

---

## 7. Crypto-specific strategy types

Some of these are strategies from earlier lessons applied to a new asset; those are noted with their cross-reference. Others exist only because of the market structure in Section 5.

**Staking and yield capture.** Hold a proof-of-stake token and stake it for the yield (Section 4). The return is the yield plus the token's price change, so this is a directional long position with a coupon, not a market-neutral one. The yield is only attractive after adjusting for issuance and price risk.

**Basis trade (cash-and-carry).** The main market-neutral strategy, and the crypto version of the carry trade from Lesson 3. When the perpetual future trades above spot, funding is positive: longs pay shorts. The trade is to buy the coin in the spot market and short the perpetual future against it. The price exposure of the two legs cancels, leaving the funding payments as the return.

    annualised carry ≈ funding rate per period × periods per day × 365

with funding commonly paid three times a day. The position is market-neutral in price but not risk-free: funding can turn negative, the exchange holding the position can fail (Section 8), and the two legs can be liquidated at different times in a fast move.

**Cross-exchange and triangular arbitrage.** Because the market is fragmented (Section 5), the same coin can trade at different prices on different venues. The trade buys on the cheap venue and sells on the expensive one. The constraint is that moving assets between venues is slow and sometimes capital-controlled, so the apparent profit can be unreachable in practice. This is the effect Makarov and Schoar document.

**Momentum**. Crypto shows strong time-series and cross-sectional momentum (Liu and Tsyvinski): coins that rose recently tend to keep rising over short horizons. This is the Lesson 6 strategy applied to crypto, and it works partly because the market is dominated by less sophisticated, sentiment-driven flow. It also crashes the way momentum crashes: sharp reversals after strong runs.

**Cross-sectional factor strategies**. Liu, Tsyvinski, and Wu show that a small set of factors (a market factor, size, and momentum) explains much of the cross-section of coin returns, mirroring the factor approach of Lesson 2. Long the coins with high exposure to a rewarded factor, short those with low, rebalanced regularly.

**Liquidity provision on automated market makers**. A DEX built as an automated market maker (AMM) holds a pool of two assets and quotes prices from a fixed formula, most commonly the constant-product rule x·y = k, where x and y are the quantities of the two assets. Anyone can deposit the two assets into the pool as a liquidity provider and earn a share of the trading fees. The cost is impermanent loss: because the pool always sells whichever asset is rising and buys whichever is falling, a liquidity provider ends up worse off than simply holding the two assets whenever their relative price moves. Impermanent loss is the difference between the pool position and just holding, and it grows with the size of the price move. The strategy is profitable only when the fees earned exceed the impermanent loss, which makes it a bet that the pair will trade sideways with high volume.

**Sentiment strategies**. The sentiment pipeline from Lesson 7 applies directly and is unusually effective here, because crypto prices are driven by sentiment more than fundamentals and much of the discussion is public on social media. The same look-ahead and crowding warnings from Lesson 7 apply, amplified by how fast the signal decays.

---

## 8. Risks that are not price risk

Crypto carries several risks that do not appear in a price series and are **missed by any backtest on prices alone**. They are the reason many **crypto losses have come from the infrastructure rather than the market**.

**Custody and counterparty risk**. If assets are held on an exchange, they are only as safe as that exchange. The collapse of **FTX in 2022 wiped out customers** whose assets the exchange had misused, despite the underlying coins never going to zero. Any strategy run on an exchange inherits that exchange's solvency risk as a real, uncompensated exposure.

**Smart-contract risk**. Strategies run on-chain (DEX liquidity provision, DeFi yield) depend on programs that can contain bugs or be exploited (**Security risk**), in which case the deposited capital can be drained irreversibly. This risk is specific to each protocol and does not diversify away by holding more positions in the same protocol.

**Regulatory risk**. The legal status of tokens, staking, and exchanges is unsettled and varies by country, and a ruling can remove a strategy or a venue at short notice. This is a discrete, hard-to-hedge risk rather than a continuous one.

**Liquidity and manipulation**. Outside the largest coins, order books are thin, and a position can be impossible to exit at the quoted price. Thin markets are also more open to manipulation, so a backtested signal on a small coin may be trading against activity that will not repeat.



The common thread is that the reported return series understates the true risk, which is the same warning as for the event-driven strategies of Lesson 7 and is the reason the metrics of Lesson 8 are necessary but not sufficient here. A full **risk assessment has to include the venue and the infrastructure, not only the price**.

---

## Strategies used in practice

A reference list of the constructions above under their industry names.

**Directional and factor**
- Long BTC/ETH with staking yield: a directional position with a coupon (Section 4, 7).
- Time-series and cross-sectional momentum: the Lesson 6 strategy on coins (Section 7).
- Cross-sectional factor portfolios: long/short on market, size, and momentum factors (Section 7).

**Market-neutral and arbitrage**
- Basis / cash-and-carry: capture the perpetual funding rate, hedged with spot (Section 7). The main institutional market-neutral trade.
- Cross-exchange and triangular arbitrage: exploit price gaps across fragmented venues (Section 7).
- Stablecoin and de-peg trades: trade a stablecoin's deviation from its peg, betting on reversion or on collapse (Section 3).

**Yield and liquidity**
- AMM liquidity provision: earn trading fees, bearing impermanent loss (Section 7).
- DeFi yield and liquid staking: layered yield strategies with layered smart-contract and de-peg risk (Section 4).

**Sentiment**
- Social-media and news sentiment signals: the Lesson 7 pipeline applied to crypto (Section 7).

---

## Empirical evidence

Crypto has produced **high average returns with volatility and drawdowns several times those of equities**, and with heavy tails and negative skew that make the Sharpe ratio an optimistic summary (Liu and Tsyvinski). **Momentum** and a small set of factors explain much of the cross-section of returns, so the factor approach of the equity lessons transfers (Liu, Tsyvinski, and Wu). **Cross-exchange price gaps** were large and persistent, showing real but hard-to-capture arbitrage because capital cannot move freely between venues (Makarov and Schoar). The diversification argument has weakened as the correlation with equities turned positive in risk-off periods, and the inflation-hedge claim is not supported by the 2021–2022 episode. Across all of this, the **largest realised losses in the market came not from price moves but from failed venues**, failed stablecoins, and exploited contracts, which is why Section 8's risks belong in any evaluation.

---

## Home tasks

Use free data (price and market data from Binance, Coinbase, or CoinGecko APIs, or from Kaggle datasets; on-chain and funding data from exchange APIs). Report results with full set of metrics from Lesson 8.

1. Crypto versus equities: the risk/return comparison.
   Over a common multi-year window, compute annualised return, volatility, Sharpe ratio, maximum drawdown, skewness, and kurtosis for BTC, ETH, and a broad equity index. Present them side by side and state plainly which risk metrics are understated by the volatility-based numbers.
   Stretch: compute the rolling 90-day correlation between BTC and the equity index over the sample, and show how it changed around the 2020 and 2022 stress periods, linking the result to the regime-dependent correlation idea from Lesson 4.

2. The basis (cash-and-carry) trade.
   Collect the perpetual funding rate for BTC or ETH over at least a year, annualise it, and construct the return of a spot-long / perp-short position that captures the funding. Report the annualised carry and its volatility, and identify the periods when funding turned negative.
   Stretch: add realistic costs (trading fees on both legs, and a scenario where one leg is liquidated in a fast move) and report how much of the gross carry survives. Discuss the uncompensated exchange-solvency risk that no price backtest captures (Section 8).

3. Crypto momentum.
   For the 20 to 30 largest coins, build a cross-sectional momentum strategy (each period, long the top-quintile past performers, short the bottom quintile), and report its return, volatility, and drawdown against a simple buy-and-hold of BTC.
   Stretch: measure the strategy's worst reversals ("momentum crashes") and test whether scaling position size down after high-volatility periods improves the drawdown, connecting the result to the momentum-crash discussion in Lesson 6.

4. Stablecoin peg stability.
   For two or three stablecoins of different designs (one fiat-collateralised, one crypto-collateralised, and if data allows a failed algorithmic one such as UST), plot the deviation from one dollar over time and quantify how often and how far each strayed from the peg.
   Stretch: relate the size of the de-peg episodes to market-wide stress (a crypto or equity risk-off measure), and discuss what a "de-peg reversion" trade would have earned and how it would have lost in the case that did not revert.

5. Impermanent loss for a liquidity provider.
   For a constant-product AMM pool of two assets, simulate the impermanent loss over a historical price path of the pair, and compare the liquidity-provider position (holding in the pool) to simply holding the two assets. Report the impermanent loss as a function of the size of the price move.
   Stretch: add an assumed fee income (a fee rate times a plausible trading volume) and find the volume level at which fees offset the impermanent loss, stating the condition under which providing liquidity beats holding.
