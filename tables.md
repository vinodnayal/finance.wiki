
table name : assets
-- different assets 

table name : sectors
for all sectors it has ETF sector symbol as a representation for that sector

 table name :perf_returns
-- performance returns across diff time period , it contains prices at
monthly,quarterly,yearly level , performance can be calculated by joining with live_symbol 
last - price at specific interval


table name : technical_symbol :

technicals of all symbols are present in this table like beta rsi

alert_types - alert types like key reversal , volumne up /down , etc
notable_moves_types - all notable moves , they are sub list of alert_types .
trendtype - trend like short term medium and long term


spy_technical : technical details aggregated for spy 500 symbols

historicaldates : for historical dates like today tomorrow , 5 days back quarterly etc dates



