# 🤖 Supervisore AI — 2027-01-02

## Performance settimana

- **per_fattore_di_rischio:** {'n': 1, 'vincenti': 0, 'win_rate_pct': 0.0, 'pl_totale_usd': -4.42, 'pl_medio_pct': -3.17, 'n_con_rischio_noto': 1, 'R_medio': -1.0, 'R_totale': -1.0, 'R_migliore': -1.0, 'R_peggiore': -1.0, 'R_vincita_media': 0.0, 'R_perdita_media': -1.0, 'operazioni_perse_sostenibili_per_vincita': 0.0, 'dettaglio': ['NVDA -3.17% (-1.00R)']}
- **realized_pnl_closed_trades:** -4.42
- **n_closed_trades_week:** 1
- **win_rate_pct:** 0.0
- **best_trade:** -4.42
- **worst_trade:** -4.42
- **closed_detail:** ['NVDA -4.42']
- **open_positions:** ['COIN qty=2 uPL=-2.94', 'CSX qty=5 uPL=0.3', 'HOOD qty=3 uPL=-0.3']
- **unrealized_pnl_open:** -2.94
- **n_fills_week:** 13
- **note:** P&L per round-trip effettivamente chiusi (acquisti e vendite abbinati, anche su piu' giorni). Le posizioni ancora aperte sono conteggiate a parte.
- **saldo_conto_paper:** 99935.31
- **capitale_operativo_strategia:** 802.17
- **rendimento_settimana_pct:** -0.55
- **nota_capitale:** Il conto paper ha un saldo grande, ma la strategia dimensiona le posizioni SOLO su 'capitale_operativo_strategia' (simulazione di un conto reale piccolo). Valuta le performance in rapporto a quest'ultimo, non al saldo del conto.
- **confronto_con_indice:** {'riferimento': 'SPY', 'strategia_pct': 45.85, 'riferimento_pct': -0.83, 'alpha_pct': 46.68, 'giudizio': 'la strategia ha battuto il riferimento'}
- **storico_dall_avvio:** {'da': '2026-07-29', 'n': 80, 'vincenti': 32, 'win_rate_pct': 40.0, 'pl_totale_usd': 531.14, 'pl_medio_pct': 0.34, 'n_con_rischio_noto': 78, 'R_medio': 0.05, 'R_totale': 3.96, 'R_migliore': 2.94, 'R_peggiore': -2.12, 'R_vincita_media': 1.72, 'R_perdita_media': -0.99, 'operazioni_perse_sostenibili_per_vincita': 1.7, 'alpha': {'n_confrontabili': 80, 'alpha_medio_per_operazione_pct': 0.3, 'quota_che_batte_il_mercato_pct': 41.2, 'migliore_pct': 10.77, 'peggiore_pct': -6.75, 'nota': "Questi campi misurano la QUALITA' delle singole scelte, NON il risultato del portafoglio: sommarli o interpretarli come sovraperformance e' sbagliato, perche' ogni posizione impegna solo una parte del capitale e dura pochi giorni mentre l'indice compone sempre. Per giudicare se la strategia sta battendo il mercato esiste UN SOLO numero valido: 'alpha_pct' dentro 'confronto_con_indice'. Operazioni mediamente buone possono benissimo convivere con un alpha di portafoglio nullo o negativo."}, 'ultime_10': ['NVDA -3.05% (-1.00R)', 'NFLX +6.02% (+2.02R)', 'PFE -2.91% (-1.01R)', 'INTC +4.99% (+1.27R)', 'SMCI +5.88% (+1.87R)', 'ORCL -4.57% (-1.90R)', 'GOOGL -1.76% (-0.59R)', 'PFE +1.34% (+0.44R)', 'NFLX -1.11% (-0.37R)', 'NVDA -3.17% (-1.00R)']}
- **nota_storico:** 'storico_dall_avvio' contiene TUTTE le operazioni dall'inizio della strategia ed e' la base su cui giudicare. I campi settimanali servono solo a vedere cosa e' successo di recente: non trarne conclusioni statistiche, una settimana contiene troppe poche operazioni.
- **registro_decisioni:** {'in_sospeso': 3, 'risolte': 4, 'totali': 72, 'chiuse': 69}

## Analisi

Lo storico completo (80 operazioni) mostra una strategia solida: win rate 40% ma con R_vincita_media 1.72 contro R_perdita_media -0.99, quindi il profilo rischio/rendimento e' favorevole (R_totale +3.96, P&L +531 USD). L'alpha di portafoglio nel confronto con l'indice e' fortemente positivo (+46.68%), segno che la strategia sta battendo il riferimento. La settimana recente (1 solo trade chiuso, NVDA -4.42) non ha significativita' statistica e non giustifica alcuna modifica. Il sistema funziona: win rate e R coerenti, edge positivo. Non ci sono segnali chiari che indichino un problema strutturale in nessuno dei parametri modificabili. In linea con il principio di non modificare per il gusto di farlo e di essere prudenti, mantengo la configurazione attuale.

## Modifiche applicate

- nessuna