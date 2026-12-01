# LlamaRisk - Monthly Community Update 

# November 2026

## Overview

LlamaRisk presents our November 2026 monthly update, summarizing key activities and outlining upcoming priorities.

## Highlights

### Recommendations and inputs

#### Asset onboarding
* [\[Direct-To-AIP\] Onboard PT-sUSDe-28JAN2027 to Aave V3 Plasma Instance](https://governance.aave.com/t/direct-to-aip-onboard-pt-susde-28jan2027-to-aave-v3-plasma-instance/25902/2) - Supported onboarding given the 76-day maturity horizon justifying integration efforts and its role as the rollover destination for PT-sUSDe-22OCT2026, whose supply on Aave V3 Plasma peaked at 153.6M PT in August. The Pendle pool held about $1.04M in liquidity, most of it added on November 4.
* [\[ARFC\] Expand Coinbase Tokenized Equities on Base](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441) - Proposed onboarding six Coinbase tokenized equities (NFLXc, ORCLc, PLTRc, AMDc, NOWc, and MSTRc) as collateral on the Mag-7 Spoke of the Aave V4 Equities Hub, with collateral factors between 47% and 65% set by each stock's one-year volatility. Add caps are set at $5M per token, while the spoke's unchanged $21M USDC draw cap bounds what the hub lends against the equities.
    * [Anthropic (ANTc)](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441/3) - Added ANTc at a 45% collateral factor following Anthropic's November 19 IPO, set below the values implied by the Binance pre-IPO perpetual and by the volatility of past US IPOs, as the stock had a single trading session at the time of review.
    * [Parameter update](https://governance.aave.com/t/arfc-expand-coinbase-tokenized-equities-on-base/26441/6) - Based on community feedback, lowered the NFLXc collateral factor to 60%, set MSTRc to a 40% collateral factor with an 8% maximum liquidation bonus and half the add cap, and lowered the ANTc add cap to $1M.
* [\[Direct-to-AIP\] Asset Listing - syrupUSDC X Layer](https://governance.aave.com/t/direct-to-aip-asset-listing-syrupusdc-x-layer/25855/2) - Supported listing as collateral within a dedicated stablecoin E-Mode, conditional on the repayment and closure of an intercompany loan from syrupUSDG to a Maple-owned wallet, a written commitment from Maple that no syrup pool lends to or is funded by another Maple pool while listed on Aave, and $2M of DEX liquidity seeded on X Layer. An [addendum](https://governance.aave.com/t/direct-to-aip-asset-listing-syrupusdc-x-layer/25855/3) confirmed on November 30 that all three conditions were met. A full risk assessment was [provided separately](https://governance.aave.com/t/syrup-usdc-syrupusdc-on-aave-x-layer-assessments/26521/2).
* [\[Direct-to-AIP\] Asset Listing - syrupUSDG Arbitrum](https://governance.aave.com/t/direct-to-aip-asset-listing-syrupusdg-arbitrum/25851/2) - Supported listing under the same intercompany loan and pool isolation conditions as syrupUSDC, with a 20M supply cap sized to about $1M of DEX liquidity on Arbitrum. Both conditions were [met on November 30](https://governance.aave.com/t/direct-to-aip-asset-listing-syrupusdg-arbitrum/25851/3), and the listing will follow once USDG is added to the instance. A separate $30.0M loan to the same Maple wallet, secured by 771.96 BTC, remains open and under monitoring. A full risk assessment was [provided separately](https://governance.aave.com/t/syrupusdg-on-aave-arbitrum-assessments/26531/2).

#### New chain
* [\[ARFC\] Aave V4 Deployment on Tempo](https://governance.aave.com/t/arfc-aave-v4-deployment-on-tempo/25857/6) - Provisionally supported deploying Aave V4 on Tempo, with activation conditional on a published external audit of the live node and precompiles, including TIP-20 and TIP-403, with no unresolved High or Critical findings, and a bug bounty paying at least $50K for a critical finding. A 2-of-5 Safe with unidentified signers can change the permissioned validator set without delay, and lending demand on the chain remains thin. Aave's governance and freeze tooling do not yet reach Tempo, so the a.DI path should be live before activation. The [initial market parameters](https://governance.aave.com/t/arfc-aave-v4-deployment-on-tempo/25857/7) consist of a Core Hub with a Main Spoke where cbBTC backs OUSD borrowing, alongside a supply-only Tokenized OUSD spoke.
    * [cbBTC](https://governance.aave.com/t/coinbase-wrapped-btc-cbbtc-on-aave-tempo-assessments/26468/2) - Supported as a collateral-only asset at a 78% collateral factor with a 250 cbBTC add cap. It is bridged from Base via CCIP, and its single Uniswap pool on Tempo is funded by one market maker, so larger liquidations rely on bridging back to Base.
    * [OUSD](https://governance.aave.com/t/openusd-ousd-on-aave-tempo-assessments/26493/2) - Supported as a borrow-only asset once Bridge places `DEFAULT_ADMIN_ROLE` behind a timelock and establishes a bug bounty covering its contracts, two steps Bridge stated are unlikely before the end of 2026. At the time of review, a single EOA held administrative control over the token and its upgradeable issuer contract.

### Research and analysis
* [\[ARFC\] Repositioning Aave V3 Core Around Established & Liquid Collateral](https://governance.aave.com/t/arfc-repositioning-aave-v3-core-around-established-liquid-collateral/26191) - Proposed repositioning Aave V3 Core around liquid, blue-chip collateral, with broader asset classes served by Aave V4, where Collateral Risk prices the additional risk of each asset. The scope covers rsETH, osETH, LBTC, tBTC, rETH, and lower-exposure reserves, which hold $1.33B of collateral against $1.03B of debt and generate about $3.7M a year of DAO revenue. The initial measures freeze each reserve and set its LTV to 0 without affecting existing positions. Liquidation threshold reductions and a WETH borrow rate increase, paired with targeted rebates, would be approved only where migration does not happen. The ARFC [passed Snapshot](https://snapshot.org/#/aavedao.eth/proposal/0x7ed3e17373060128618599b425fd0b4312bea86fcd903a1aa99c2622403f7f98) on November 19 with 393.7K AAVE in favor and none against.
* [\[ARFC\] Dynamic Caps Oracle: Rate Limiter](https://governance.aave.com/t/arfc-dynamic-caps-oracle-rate-limiter/26219) - Proposed LlamaGuard Caps, a borrow rate limiter for Aave V3 on Chainlink CRE that keeps each borrow cap a buffer above the reserve's debt and refills it after a delay, within the maximum set by Risk Stewards or governance. At indicative values of 10% of debt between $1M and $25M and a 30-minute delay, a replay of the past year shows the $123M rsETH-related draw on Core WETH would have taken over two hours to complete instead of minutes. The friction falls mainly on the Core reserves, where some organic borrowers would face delays, and a dedicated pathway is planned for institutional clients and other large borrowers.
* [\[ARFC\] Collateral Factor Update for Coinbase Tokenized Equities on Base](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482) - Proposed updating the collateral factors of the eight Coinbase tokenized equities on the Equities Hub, as the volatility of the typical S&P 500 stock has risen from 27.9% to 34.1% since the start of 2026. MSFTc, AAPLc, GOOGLc, AMZNc, and NVDAc move to the 65% maximum, SPCXc moves to 53%, and METAc and TSLAc are unchanged, with no position liquidated by the update. An [addendum](https://governance.aave.com/t/arfc-collateral-factor-update-for-coinbase-tokenized-equities-on-base/26482/3) applied the revised NFLXc, MSTRc, and ANTc parameters.
* [\[Direct-to-AIP\] CAPO SnapshotRatio Update Across Aave V3: November 2026](https://governance.aave.com/t/direct-to-aip-capo-snapshotratio-update-across-aave-v3-november-2026/25837) - Refreshed the `snapshotRatio` proposal with the latest data, now covering 30 reserves across 13 Aave V3 instances selected using the deficit-trigger condition. The widest spread between the CAPO upper bound and the current ratio was 17.49% on wstETH on Optimism, where the snapshot was 1,016 days old.

### Incident response
* [Binance Hot Wallet Exploit: Aave's Response](https://governance.aave.com/t/binance-hot-wallet-exploit-aaves-response/25954/25) - Provided an update after Binance resumed withdrawals and outflows stabilized, with LTV restored to pre-freeze configurations for the non-stablecoin keep-list assets, including WAVAX, sAVAX, WPOL, and XAUt on Aave V3 and XAUt, PAXG, WAVAX, and sAVAX on Aave V4. The temporary Slope2 reductions were reverted on November 1, while USDT, USDC, and USDT0 remain at LTV 0, with their restoration the next step under consideration.

### Risk Stewards
The following proposals were published by us to update risk parameters via risk stewards:
* [Risk Stewards: Borrow Cap Increases on Aave V3 / 2026.11.01](https://governance.aave.com/t/risk-stewards-borrow-cap-increases-on-aave-v3-2026-11-01/25974)
* [Risk Stewards: Add Cap Increases on Aave V4 / 2026.11.01](https://governance.aave.com/t/risk-stewards-add-cap-increases-on-aave-v4-2026-11-01/25975)
* [Risk Stewards: Supply and Borrow Cap Increases on Aave V3 / 2026.11.02](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-increases-on-aave-v3-2026-11-02/25980)
* [Risk Stewards: Supply and Borrow Cap Changes on Aave V3 / 2026.11.03](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-11-03/25987)
* [Risk Stewards: Cap and IRM Changes on Aave V4 / 2026.11.03](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v4-2026-11-03/25988)
* [Risk Stewards: Cap and IRM Changes on Aave V3 / 2026.11.04](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v3-2026-11-04/26010)
* [Risk Stewards: Cap Increases on Aave V4 / 2026.11.04](https://governance.aave.com/t/risk-stewards-cap-increases-on-aave-v4-2026-11-04/26011)
* [Risk Stewards: Cap and IRM Changes on Aave V4 / 2026.11.06](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v4-2026-11-06/26073)
* [Risk Stewards: Cap and IRM Changes on Aave V3 / 2026.11.06](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v3-2026-11-06/26078)
* [Risk Stewards: Supply and Borrow Cap Increases on Aave V3 / 2026.11.08](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-increases-on-aave-v3-2026-11-08/26107)
* [Risk Stewards: Supply and Borrow Cap Changes on Aave V3 / 2026.11.09](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-11-09/26145)
* [Risk Stewards: Supply and Borrow Cap Changes on Aave V3 / 2026.11.10](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-11-10/26181)
* [Risk Stewards: Borrow Cap Increases on Aave V3 / 2026.11.12](https://governance.aave.com/t/risk-stewards-borrow-cap-increases-on-aave-v3-2026-11-12/26233)
* [Risk Stewards: Cap Increases on Aave V4 / 2026.11.13](https://governance.aave.com/t/risk-stewards-cap-increases-on-aave-v4-2026-11-13/26316)
* [Risk Stewards: Supply and Borrow Cap Changes on Aave V3 / 2026.11.13](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-11-13/26317)
* [Risk Stewards: Supply and Borrow Cap Increases on Aave V3 / 2026.11.15](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-increases-on-aave-v3-2026-11-15/26376)
* [Risk Stewards: Supply and Borrow Cap Changes on Aave V3 / 2026.11.17](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-changes-on-aave-v3-2026-11-17/26415)
* [Risk Stewards: Cap and IRM Changes on Aave V3 / 2026.11.18](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v3-2026-11-18/26439)
* [Risk Stewards: Cap and IRM Changes on Aave V4 / 2026.11.18](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v4-2026-11-18/26440)
* [Risk Stewards: Supply and Borrow Cap and IRM Changes on Aave V3 / 2026.11.19](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-and-irm-changes-on-aave-v3-2026-11-19/26447)
* [Risk Stewards: Supply and Borrow Cap and IRM Changes on Aave V3 / 2026.11.20](https://governance.aave.com/t/risk-stewards-supply-and-borrow-cap-and-irm-changes-on-aave-v3-2026-11-20/26457)
* [Risk Stewards: Cap Changes on Aave V4 / 2026.11.20](https://governance.aave.com/t/risk-stewards-cap-changes-on-aave-v4-2026-11-20/26458)
* [Risk Stewards: Borrow Cap Increases on Aave V3 / 2026.11.21](https://governance.aave.com/t/risk-stewards-borrow-cap-increases-on-aave-v3-2026-11-21/26470)
* [Risk Stewards: Supply Cap Changes on Aave V3 / 2026.11.23](https://governance.aave.com/t/risk-stewards-supply-cap-changes-on-aave-v3-2026-11-23/26479)
* [Risk Stewards: Add Cap Increases on Aave V4 / 2026.11.23](https://governance.aave.com/t/risk-stewards-add-cap-increases-on-aave-v4-2026-11-23/26481)
* [Risk Stewards: Supply Cap Increases on Aave V3 / 2026.11.24](https://governance.aave.com/t/risk-stewards-supply-cap-increases-on-aave-v3-2026-11-24/26485)
* [Risk Stewards: Draw Cap Increases on Aave V4 / 2026.11.24](https://governance.aave.com/t/risk-stewards-draw-cap-increases-on-aave-v4-2026-11-24/26486)
* [Risk Stewards: Cap and IRM Changes on Aave V3 / 2026.11.25](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v3-2026-11-25/26495)
* [Risk Stewards: Add and Draw Cap Increases on Aave V4 / 2026.11.25](https://governance.aave.com/t/risk-stewards-add-and-draw-cap-increases-on-aave-v4-2026-11-25/26502)
* [Risk Stewards: IRM Changes on Aave V3 / 2026.11.26](https://governance.aave.com/t/risk-stewards-irm-changes-on-aave-v3-2026-11-26/26515)
* [Risk Stewards: Cap and IRM Changes on Aave V3 / 2026.11.27](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v3-2026-11-27/26529)
* [Risk Stewards: Cap and IRM Changes on Aave V4 / 2026.11.27](https://governance.aave.com/t/risk-stewards-cap-and-irm-changes-on-aave-v4-2026-11-27/26530)

### Community Engagement
* [LlamaGuard PT Agents on X Layer](https://x.com/LlamaRisk/status/2117596920046583968): Announced that PT-USDG-25FEB2027 on Aave V3 X Layer is live with automated risk parameter updates, making X Layer the fourth Aave chain running LlamaGuard PT agents after Ethereum, Plasma, and Monad.
* [Tokenized Equities Under Stress](https://x.com/LlamaRisk/status/2118394846138536329): Reported that Aave V4's tokenized equity markets on Base stayed fully functional during the November 5 US stock selloff, with TSLAc down 10.4%, only $393 of the roughly $15M supplied liquidated, and no bad debt.
* [Unchained Podcast](https://x.com/LlamaRisk/status/2119796778799333854): LlamaRisk's CEO discussed how Aave's modular design pairs fast risk execution with governance-set guardrails.
* [Aave Market Update: Nov 12-15 Volatility](https://x.com/LlamaRisk/status/2122020541057925629): Published a review of Aave markets through the selloff in which ETH fell 16.7% and BTC 15.8%.
* [Flight to Safety](https://x.com/LlamaRisk/status/2123818995531080064): Reported that Aave V3 USDC supply rose $1.5B in 24 hours to $5.0B, overtaking WETH as the largest supplied asset, with no bad debt through the drawdown.
* [Expanding the Equities Hub](https://x.com/LlamaRisk/status/2123445985225687171): Summarized the proposal to add six Coinbase tokenized equities to the Aave V4 Equities Hub on Base, growing it from 8 to 14 stocks.
* [LlamaGuard Caps](https://x.com/LlamaRisk/status/2125204612575871105): Explained how dynamic borrow caps will work on Aave V3, with one agent adding room as organic demand uses it and another taking it back after large repayments and liquidations, while Risk Stewards and governance keep control of each cap's maximum.
* [Aave App Launch](https://x.com/LlamaRisk/status/2125684164477509676): Marked the public launch of the Aave App, where every dollar deposited backs an over-collateralized loan on an Aave market under LlamaRisk's risk management.
* [Aave Livestream](https://x.com/LlamaRisk/status/2127448943474966824): LlamaRisk's CEO and COO joined an Aave [livestream](https://x.com/aave/status/2127463337084485961) on November 30, covering LlamaRisk's risk work for the Aave DAO, the launch of LlamaGuard risk oracles, how Aave manages risk as it scales, and what it takes to support tokenized stocks on Aave V4.

## Upcoming Focus Areas
* [Risk Stewards](https://dashboard.llamarisk.com/protocols/aave/risk-parameter-updates): Maintain day-to-day risk parameter operations across Aave V3 and V4.
* [SVR Support](https://dashboard.llamarisk.com/protocols/aave/svr): Expand SVR analytics to support upcoming deployments on Avalanche, Polygon, and BNB Chain.
* LlamaGuard Caps: Calibrate the borrow rate limiter for the Aave V3 Arbitrum market launch and share the parameters with the community ahead of deployment.
* RWA Assessments: Continue due diligence for new assets, including tokenized stocks, and provide ongoing risk support across the Horizon RWA pipeline.

We welcome community feedback and suggestions. Please share any questions, ideas, or areas where you would like the LlamaRisk team to focus more.