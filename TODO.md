macd_trend in technical_symbol

numbers in 
stats_quarterly


update live_symbol
set change_pct=REPLACE(REPLACE(change_pct,"+",""),"%",""), 
 price_change=REPLACE(REPLACE(price_change,"+",""),"%","") 


