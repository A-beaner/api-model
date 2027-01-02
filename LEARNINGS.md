# LEARNINGS.md - Model Knowledge Archive

This file is the bot's long-term memory. `strategy_lab.py` appends a dated
entry after every evaluation cycle, recording which optional trading
conditions were tested against out-of-sample data, what the evidence showed,
and what the model decided to enable or disable in `strategy_config.json`.

## How to read this

- Each entry lists every condition with **ENABLED** or **OFF** and the
  measured evidence (JSON) behind the decision.
- Decisions are re-evaluated as the data cache grows, so conditions can turn
  on or off over time as the market regime changes.
- `strategy_config.json` is the machine-readable counterpart;
  `paper_trading.py` obeys it on every run.

## 2026-09-22 04:25 UTC

Evaluated 30 tickers, 1745 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00177, "fwd_below_sma50": 0.00329}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00273, "fwd_non_friday": 0.00218}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0329}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00258, "fwd_after_up_day": 0.00195}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-22 22:22 UTC

Evaluated 30 tickers, 1769 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00192, "fwd_below_sma50": 0.00373}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00406, "fwd_non_friday": 0.00218}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0282}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00292, "fwd_after_up_day": 0.00211}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-22 22:55 UTC

Evaluated 30 tickers, 1769 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00192, "fwd_below_sma50": 0.00373}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00406, "fwd_non_friday": 0.00218}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0282}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00292, "fwd_after_up_day": 0.00211}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-23 04:23 UTC

Evaluated 30 tickers, 1769 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00192, "fwd_below_sma50": 0.00373}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00406, "fwd_non_friday": 0.00218}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0282}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00292, "fwd_after_up_day": 0.00211}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-23 22:27 UTC

Evaluated 30 tickers, 1799 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00121, "fwd_below_sma50": 0.00346}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00385, "fwd_non_friday": 0.00154}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0482}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00275, "fwd_after_up_day": 0.00115}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-24 03:53 UTC

Evaluated 40 tickers, 2364 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00152, "fwd_below_sma50": 0.00352}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.0026, "fwd_non_friday": 0.0021}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0393}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00254, "fwd_after_up_day": 0.00184}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-24 12:27 UTC

Evaluated 40 tickers, 2364 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00152, "fwd_below_sma50": 0.00352}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.0026, "fwd_non_friday": 0.0021}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0393}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00254, "fwd_after_up_day": 0.00184}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-25 22:38 UTC

Evaluated 40 tickers, 2381 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.0016, "fwd_below_sma50": 0.00346}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00254, "fwd_non_friday": 0.00216}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.043}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00239, "fwd_after_up_day": 0.00207}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-29 23:06 UTC

Evaluated 40 tickers, 2382 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00168, "fwd_below_sma50": 0.00347}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.0021, "fwd_non_friday": 0.00235}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.04}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00256, "fwd_after_up_day": 0.00204}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-30 17:41 UTC

Evaluated 40 tickers, 2376 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00175, "fwd_below_sma50": 0.00319}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.00216, "fwd_non_friday": 0.00227}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0367}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00252, "fwd_after_up_day": 0.00199}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-09-30 23:08 UTC

Evaluated 40 tickers, 2376 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00175, "fwd_below_sma50": 0.00319}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.00216, "fwd_non_friday": 0.00227}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0367}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00252, "fwd_after_up_day": 0.00199}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-02 23:09 UTC

Evaluated 50 tickers, 2961 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00144, "fwd_below_sma50": 0.00244}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00191, "fwd_non_friday": 0.0018}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0253}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00187, "fwd_after_up_day": 0.00178}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-06 00:54 UTC

Evaluated 50 tickers, 2953 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00139, "fwd_below_sma50": 0.00247}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00187, "fwd_non_friday": 0.00179}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0317}`
- **cooldown**: ENABLED - `{"fwd_after_down_day": 0.00177, "fwd_after_up_day": 0.00183}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-06 23:12 UTC

Evaluated 50 tickers, 2969 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00139, "fwd_below_sma50": 0.00254}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00195, "fwd_non_friday": 0.00181}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0366}`
- **cooldown**: ENABLED - `{"fwd_after_down_day": 0.00181, "fwd_after_up_day": 0.00186}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-07 23:40 UTC

Evaluated 50 tickers, 2969 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00148, "fwd_below_sma50": 0.00248}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00206, "fwd_non_friday": 0.00182}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0375}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00194, "fwd_after_up_day": 0.00178}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-09 23:25 UTC

Evaluated 60 tickers, 3541 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00171, "fwd_below_sma50": 0.0023}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00215, "fwd_non_friday": 0.00188}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0362}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00209, "fwd_after_up_day": 0.00177}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-13 01:34 UTC

Evaluated 60 tickers, 3543 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00184, "fwd_below_sma50": 0.00215}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00205, "fwd_non_friday": 0.00194}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.044}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00213, "fwd_after_up_day": 0.00179}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-14 00:17 UTC

Evaluated 60 tickers, 3561 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00177, "fwd_below_sma50": 0.00213}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00218, "fwd_non_friday": 0.00184}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0457}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00206, "fwd_after_up_day": 0.00175}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-14 22:28 UTC

Evaluated 60 tickers, 3573 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00196, "fwd_below_sma50": 0.00231}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00265, "fwd_non_friday": 0.00197}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0249}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00228, "fwd_after_up_day": 0.00192}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-16 22:11 UTC

Evaluated 70 tickers, 4118 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00174, "fwd_below_sma50": 0.00227}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.0021, "fwd_non_friday": 0.00193}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0313}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00227, "fwd_after_up_day": 0.00164}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-22 22:36 UTC

Evaluated 80 tickers, 4685 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00163, "fwd_below_sma50": 0.00218}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.00138, "fwd_non_friday": 0.00197}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0252}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00232, "fwd_after_up_day": 0.00138}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-23 22:31 UTC

Evaluated 80 tickers, 4702 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00164, "fwd_below_sma50": 0.0023}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.00152, "fwd_non_friday": 0.002}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0255}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00243, "fwd_after_up_day": 0.00138}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-26 23:15 UTC

Evaluated 80 tickers, 4686 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00159, "fwd_below_sma50": 0.00222}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.00147, "fwd_non_friday": 0.00193}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0258}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00243, "fwd_after_up_day": 0.00125}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-27 23:05 UTC

Evaluated 80 tickers, 4663 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00168, "fwd_below_sma50": 0.00213}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.00155, "fwd_non_friday": 0.00194}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0262}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00239, "fwd_after_up_day": 0.00132}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-28 23:24 UTC

Evaluated 80 tickers, 4719 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00154, "fwd_below_sma50": 0.00224}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.00159, "fwd_non_friday": 0.00188}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0221}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.0023, "fwd_after_up_day": 0.00134}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-10-30 23:07 UTC

Evaluated 90 tickers, 5260 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00163, "fwd_below_sma50": 0.00176}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.0015, "fwd_non_friday": 0.00172}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0235}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00197, "fwd_after_up_day": 0.00138}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-03 01:46 UTC

Evaluated 90 tickers, 5256 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00161, "fwd_below_sma50": 0.00164}`
- **weekend_rule**: ENABLED - `{"fwd_friday": 0.0015, "fwd_non_friday": 0.00165}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0245}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00198, "fwd_after_up_day": 0.00125}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-04 00:06 UTC

Evaluated 90 tickers, 5273 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00167, "fwd_below_sma50": 0.00174}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00185, "fwd_non_friday": 0.00167}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0261}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00205, "fwd_after_up_day": 0.00133}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-05 00:31 UTC

Evaluated 100 tickers, 5938 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.0014, "fwd_below_sma50": 0.00179}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00175, "fwd_non_friday": 0.00152}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0252}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00193, "fwd_after_up_day": 0.00118}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-06 00:32 UTC

Evaluated 100 tickers, 5930 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00146, "fwd_below_sma50": 0.00178}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00168, "fwd_non_friday": 0.00157}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0249}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00208, "fwd_after_up_day": 0.00108}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-06 23:49 UTC

Evaluated 100 tickers, 5928 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00149, "fwd_below_sma50": 0.0018}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00175, "fwd_non_friday": 0.00159}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0166}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00209, "fwd_after_up_day": 0.00112}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-10 02:24 UTC

Evaluated 100 tickers, 5940 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00134, "fwd_below_sma50": 0.00182}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00172, "fwd_non_friday": 0.0015}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.018}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00196, "fwd_after_up_day": 0.00109}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-11 00:12 UTC

Evaluated 100 tickers, 5959 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00143, "fwd_below_sma50": 0.00193}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00229, "fwd_non_friday": 0.00149}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: ENABLED - `{"p_up_vs_fwd_corr": 0.0225}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00202, "fwd_after_up_day": 0.00123}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-12 01:40 UTC

Evaluated 109 tickers, 6432 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00137, "fwd_below_sma50": 0.00168}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00218, "fwd_non_friday": 0.00134}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.017}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00197, "fwd_after_up_day": 0.00101}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-13 00:41 UTC

Evaluated 109 tickers, 6451 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00139, "fwd_below_sma50": 0.00184}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00235, "fwd_non_friday": 0.0014}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0133}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00198, "fwd_after_up_day": 0.00116}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-14 00:28 UTC

Evaluated 109 tickers, 6428 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00131, "fwd_below_sma50": 0.00189}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00236, "fwd_non_friday": 0.00137}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0112}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00196, "fwd_after_up_day": 0.00113}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-17 02:37 UTC

Evaluated 109 tickers, 6434 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00133, "fwd_below_sma50": 0.00179}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00217, "fwd_non_friday": 0.00138}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0145}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00194, "fwd_after_up_day": 0.00108}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-18 01:48 UTC

Evaluated 109 tickers, 6444 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00127, "fwd_below_sma50": 0.00178}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00197, "fwd_non_friday": 0.00137}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0135}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00194, "fwd_after_up_day": 0.001}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-11-27 02:21 UTC

Evaluated 128 tickers, 7592 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00103, "fwd_below_sma50": 0.00148}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00179, "fwd_non_friday": 0.00109}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0134}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00168, "fwd_after_up_day": 0.00074}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-01 09:02 UTC

Evaluated 128 tickers, 7566 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.0011, "fwd_below_sma50": 0.00155}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00193, "fwd_non_friday": 0.00115}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0139}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00169, "fwd_after_up_day": 0.00088}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-05 01:59 UTC

Evaluated 137 tickers, 8222 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00101, "fwd_below_sma50": 0.0015}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00199, "fwd_non_friday": 0.00105}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0132}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.0016, "fwd_after_up_day": 0.00082}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-08 06:31 UTC

Evaluated 137 tickers, 8235 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00101, "fwd_below_sma50": 0.00147}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00196, "fwd_non_friday": 0.00104}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0147}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00159, "fwd_after_up_day": 0.00082}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-09 04:14 UTC

Evaluated 137 tickers, 8204 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00099, "fwd_below_sma50": 0.00149}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00177, "fwd_non_friday": 0.00108}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0123}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00159, "fwd_after_up_day": 0.0008}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-10 08:29 UTC

Evaluated 147 tickers, 8878 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00092, "fwd_below_sma50": 0.00141}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00201, "fwd_non_friday": 0.00093}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0067}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00152, "fwd_after_up_day": 0.00072}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-11 09:49 UTC

Evaluated 147 tickers, 8855 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00091, "fwd_below_sma50": 0.0014}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00203, "fwd_non_friday": 0.00091}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0071}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00147, "fwd_after_up_day": 0.00075}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-12 10:14 UTC

Evaluated 147 tickers, 8850 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00085, "fwd_below_sma50": 0.00128}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.002, "fwd_non_friday": 0.00082}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0086}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.0014, "fwd_after_up_day": 0.00066}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-16 08:58 UTC

Evaluated 147 tickers, 8859 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00086, "fwd_below_sma50": 0.00132}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00204, "fwd_non_friday": 0.00083}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0071}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00145, "fwd_after_up_day": 0.00065}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-17 01:00 UTC

Evaluated 157 tickers, 9423 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00068, "fwd_below_sma50": 0.0013}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00221, "fwd_non_friday": 0.00066}`
- **exposure_cap**: ENABLED - `{"reason": "edge thin (<0.1%/day) - cap deployment"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0087}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00117, "fwd_after_up_day": 0.00074}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-17 22:57 UTC

Evaluated 157 tickers, 9437 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00075, "fwd_below_sma50": 0.00134}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.0024, "fwd_non_friday": 0.00069}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.005}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00121, "fwd_after_up_day": 0.00082}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-22 01:44 UTC

Evaluated 157 tickers, 9447 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00079, "fwd_below_sma50": 0.00141}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00235, "fwd_non_friday": 0.00077}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0063}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.0013, "fwd_after_up_day": 0.00083}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-22 23:55 UTC

Evaluated 157 tickers, 9473 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00076, "fwd_below_sma50": 0.0013}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00211, "fwd_non_friday": 0.00075}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.013}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00125, "fwd_after_up_day": 0.00075}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-23 23:48 UTC

Evaluated 157 tickers, 9486 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00077, "fwd_below_sma50": 0.0013}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00224, "fwd_non_friday": 0.00073}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0113}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00124, "fwd_after_up_day": 0.00078}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-24 23:40 UTC

Evaluated 165 tickers, 10013 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00065, "fwd_below_sma50": 0.00136}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00234, "fwd_non_friday": 0.00066}`
- **exposure_cap**: ENABLED - `{"reason": "edge thin (<0.1%/day) - cap deployment"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0148}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00122, "fwd_after_up_day": 0.00073}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-25 23:31 UTC

Evaluated 165 tickers, 10013 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00065, "fwd_below_sma50": 0.00136}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00234, "fwd_non_friday": 0.00066}`
- **exposure_cap**: ENABLED - `{"reason": "edge thin (<0.1%/day) - cap deployment"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0148}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00122, "fwd_after_up_day": 0.00073}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-29 02:33 UTC

Evaluated 165 tickers, 10019 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00063, "fwd_below_sma50": 0.00137}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00227, "fwd_non_friday": 0.00067}`
- **exposure_cap**: ENABLED - `{"reason": "edge thin (<0.1%/day) - cap deployment"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0153}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.0012, "fwd_after_up_day": 0.00074}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-30 00:54 UTC

Evaluated 165 tickers, 10019 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00061, "fwd_below_sma50": 0.00137}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00222, "fwd_non_friday": 0.00066}`
- **exposure_cap**: ENABLED - `{"reason": "edge thin (<0.1%/day) - cap deployment"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0164}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.0012, "fwd_after_up_day": 0.00072}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2026-12-31 00:34 UTC

Evaluated 165 tickers, 10059 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00075, "fwd_below_sma50": 0.00137}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00242, "fwd_non_friday": 0.00071}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.0068}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00121, "fwd_after_up_day": 0.00085}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`

## 2027-01-02 00:52 UTC

Evaluated 165 tickers, 10066 out-of-sample signals.

- **regime_filter**: OFF - `{"fwd_above_sma50": 0.00074, "fwd_below_sma50": 0.00136}`
- **weekend_rule**: OFF - `{"fwd_friday": 0.00239, "fwd_non_friday": 0.00071}`
- **exposure_cap**: OFF - `{"reason": "edge sufficient"}`
- **confidence_sizing**: OFF - `{"p_up_vs_fwd_corr": 0.009}`
- **cooldown**: OFF - `{"fwd_after_down_day": 0.00122, "fwd_after_up_day": 0.00082}`
- **correlation_guard**: ENABLED - `{"reason": "always-on structural guard"}`
- **trailing_stop**: ENABLED - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **breakeven_stop**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **partial_take_profit**: OFF - `{"reason": "exit-side condition; set by risk policy, will A/B when trade count > 100"}`
- **earnings_blackout**: OFF - `{"reason": "undetermined - needs earnings calendar feed"}`
