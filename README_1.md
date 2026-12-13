# Research — Moncef R. Meguellati

Research projects completed in the **CMI EFiQuaS** programme (Quantitative Economics & Finance) at **Université Paris-Panthéon-Assas**, supervised by faculty of the LEMMA (Laboratoire d'Économie Mathématique et de Microéconomie Appliquée).
Papers are written in French; English abstracts below.

---

## Internship research: Anticipating an Administered Exchange Rate (2025)

*Basket Reverse-Engineering and Regime-Switching Filtering of the USD/DZD Fixing*

**Author:** Moncef R. Meguellati
**Context:** Internship research report, Global Markets (FICC Sales & Trading), Société Générale Algérie (SG CIB, MENA), Algiers, June–July 2025, 14 pages
**Note:** Methods only. Under a confidentiality agreement with the bank, no proprietary data, estimated parameters or empirical results are disclosed; the only numerical illustration uses simulated data.

📄 [Read the report (PDF)](USDDZD_Fixing_Regime_Switching_SG_2025.pdf)

**Abstract.** The USD/DZD rate is not a market-clearing price but an administered fixing published by the Bank of Algeria two to three times a day, from which every dinar cross is derived. For an FX desk, the forecasting problem is therefore behavioural: what will the central bank publish next, and how likely is it to deviate from its usual rule?
- **Economic layer:** a REER-targeting model in which the fixing equals a basket of USD crosses plus a managed crawl (inflation differential, REER misalignment with a BEER equilibrium), while oil, reserves and the parallel-market premium raise the probability of discretionary adjustments.
- **Stage 1:** reverse-engineering the implicit currency basket with a Frankel–Wei-type identity, estimated by rolling Elastic Net regressions on intraday snapshots.
- **Stage 2:** a hidden Markov model with time-varying transition probabilities, estimated by EM and filtered in real time (Hamilton filter), separating mechanical from discretionary regimes.
- **Output:** a regime-mixture predictive density for the next fixing, feeding nowcasts, forward-pricing inputs and risk alerts, evaluated under a purged walk-forward protocol (Diebold–Mariano, log score, CRPS).

**Keywords:** administered exchange rates, central bank reaction function, REER, Markov switching, Hamilton filter, EM algorithm, Elastic Net, density forecasting

---

## 1. Cooperation Among Market Makers: A Repeated-Game Approach (2026)

*La fourniture de liquidité comme jeu répété : une lecture du comportement des teneurs de marché par la théorie des jeux*

**Authors:** Moncef R. Meguellati, Vadim Mishustin
**Advisor:** Prof. Nikolaos Pnevmatikos (LEMMA, Paris-Panthéon-Assas)
**Programme:** CMI 2 research project, 12 pages

📄 [Read the paper (PDF)](Liquidity_Provision_Repeated_Game_2026.pdf)

**Abstract.** Why do competing market makers sometimes supply abundant liquidity, and why can it dry up abruptly? We model the interaction of two market makers as a symmetric 2×2 game with a prisoner's dilemma structure and show formally that:
- the one-shot game has mutual withdrawal as its unique Nash equilibrium, which dries up the market yet is Pareto-dominated;
- finite repetition changes nothing;
- with an infinite horizon, maintaining liquidity is a subgame-perfect equilibrium sustained by a trigger strategy if and only if the discount factor exceeds δ* = (T − R)/(T − P);
- the folk theorem yields a continuum of equilibria, hence multiple possible levels of liquidity.

Liquidity thus appears as a fragile cooperative equilibrium and its collapse as an equilibrium breakdown, illustrated by tacit collusion on Nasdaq and the 2010 Flash Crash. Exploratory and expository work.

**Keywords:** market microstructure, game theory, repeated games, market making, bid-ask spread, folk theorem
**JEL:** C72, C73, G14

---

## 2. Price Predictability in Efficient Markets: An Equilibrium Approach (2025)

*Peut-on prédire les marchés boursiers malgré l'hypothèse d'efficience informationnelle ? Une analyse théorique et empirique*

**Authors:** Moncef R. Meguellati, Arthur Gérard
**Advisor:** Prof. Ali Skalli (LEMMA, Paris-Panthéon-Assas)
**Programme:** CMI 1 research project, July 2025, 43 pages

📄 [Read the paper (PDF)](Market_Efficiency_Predictability_2025.pdf)

**Abstract.** This paper asks whether market prediction remains possible despite the theoretical foundations of the efficient market hypothesis (Fama, 1970). It first examines the conceptual implications of the hypothesis and its three forms, and the asset pricing models built on it (CAPM, Black–Scholes, Fama–French, APT). It then confronts these predictions with empirical tests and known anomalies (calendar effects, excess volatility, bubbles), before turning to contemporary prediction methods. The evidence largely supports informational efficiency in developed markets while revealing windows of opportunity in certain time periods and market segments. Predictability appears less as an absolute impossibility than as a dynamic equilibrium in which informational profits offset the costs of acquiring and processing information.

**Keywords:** efficient market hypothesis, market predictability, asset pricing, market anomalies, financial markets

---

## In progress

**Hydrodynamic Order-Flow & ETF Market Making Engine** — CMI 3 research project (2026–2027).

---

Contact: [LinkedIn](https://www.linkedin.com/in/moncefrmeguellati/)
