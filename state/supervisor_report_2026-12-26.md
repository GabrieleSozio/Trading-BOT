# 🤖 Supervisore AI — 2026-12-26

## Performance settimana

- **per_fattore_di_rischio:** {'n': 1, 'vincenti': 0, 'win_rate_pct': 0.0, 'pl_totale_usd': -16.87, 'pl_medio_pct': -4.57, 'n_con_rischio_noto': 1, 'R_medio': -1.9, 'R_totale': -1.9, 'R_migliore': -1.9, 'R_peggiore': -1.9, 'R_vincita_media': 0.0, 'R_perdita_media': -1.9, 'operazioni_perse_sostenibili_per_vincita': 0.0, 'dettaglio': ['ORCL -4.57% (-1.90R)']}
- **realized_pnl_closed_trades:** -16.87
- **n_closed_trades_week:** 1
- **win_rate_pct:** 0.0
- **best_trade:** -16.87
- **worst_trade:** -16.87
- **closed_detail:** ['ORCL -16.87']
- **open_positions:** ['GOOGL qty=1 uPL=1.69', 'NFLX qty=3 uPL=7.41', 'PFE qty=7 uPL=3.5']
- **unrealized_pnl_open:** 12.6
- **n_fills_week:** 8
- **note:** P&L per round-trip effettivamente chiusi (acquisti e vendite abbinati, anche su piu' giorni). Le posizioni ancora aperte sono conteggiate a parte.
- **saldo_conto_paper:** 99960.1
- **capitale_operativo_strategia:** 582.43
- **rendimento_settimana_pct:** -2.9
- **nota_capitale:** Il conto paper ha un saldo grande, ma la strategia dimensiona le posizioni SOLO su 'capitale_operativo_strategia' (simulazione di un conto reale piccolo). Valuta le performance in rapporto a quest'ultimo, non al saldo del conto.
- **confronto_con_indice:** {'riferimento': 'SPY', 'strategia_pct': 5.9, 'riferimento_pct': 1.48, 'alpha_pct': 4.42, 'giudizio': 'la strategia ha battuto il riferimento'}
- **storico_dall_avvio:** {'da': '2026-07-29', 'n': 76, 'vincenti': 31, 'win_rate_pct': 40.8, 'pl_totale_usd': 540.33, 'pl_medio_pct': 0.42, 'n_con_rischio_noto': 74, 'R_medio': 0.07, 'R_totale': 5.48, 'R_migliore': 2.94, 'R_peggiore': -2.12, 'R_vincita_media': 1.76, 'R_perdita_media': -1.01, 'operazioni_perse_sostenibili_per_vincita': 1.7, 'alpha': {'n_confrontabili': 76, 'alpha_medio_per_operazione_pct': 0.38, 'quota_che_batte_il_mercato_pct': 42.1, 'migliore_pct': 10.77, 'peggiore_pct': -6.75, 'nota': "Questi campi misurano la QUALITA' delle singole scelte, NON il risultato del portafoglio: sommarli o interpretarli come sovraperformance e' sbagliato, perche' ogni posizione impegna solo una parte del capitale e dura pochi giorni mentre l'indice compone sempre. Per giudicare se la strategia sta battendo il mercato esiste UN SOLO numero valido: 'alpha_pct' dentro 'confronto_con_indice'. Operazioni mediamente buone possono benissimo convivere con un alpha di portafoglio nullo o negativo."}, 'ultime_10': ['NVDA -2.59% (-1.02R)', 'SOFI -2.71% (-1.00R)', 'NKE +5.97% (+1.94R)', 'T -3.04% (-1.00R)', 'NVDA -3.05% (-1.00R)', 'NFLX +6.02% (+2.02R)', 'PFE -2.91% (-1.01R)', 'INTC +4.99% (+1.27R)', 'SMCI +5.88% (+1.87R)', 'ORCL -4.57% (-1.90R)']}
- **nota_storico:** 'storico_dall_avvio' contiene TUTTE le operazioni dall'inizio della strategia ed e' la base su cui giudicare. I campi settimanali servono solo a vedere cosa e' successo di recente: non trarne conclusioni statistiche, una settimana contiene troppe poche operazioni.
- **registro_decisioni:** {'in_sospeso': 3, 'risolte': 5, 'totali': 68, 'chiuse': 65}

## Analisi

Lo storico completo (76 operazioni) mostra una strategia complessivamente sana: R_totale +5.48, R_medio +0.07, pl_totale +540 USD. Il win rate del 40.8% e' basso ma compensato da un rapporto vincita/perdita favorevole (R_vincita_media 1.76 contro R_perdita_media -1.01), quindi l'edge e' positivo. L'alpha di portafoglio nel confronto con l'indice e' +4.42%, segno che la strategia sta effettivamente battendo SPY. La settimana mostra una sola operazione chiusa in perdita (ORCL -4.57%), ma un solo round-trip non ha alcun valore statistico, e le posizioni aperte sono in utile (+12.6 uPL). Non ci sono segnali di deterioramento strutturale: ne' il win rate, ne' l'R medio, ne' l'alpha giustificano interventi. Modificare i parametri ora significherebbe reagire al rumore di una singola settimana. La strategia va lasciata correre.

## Modifiche applicate

- nessuna