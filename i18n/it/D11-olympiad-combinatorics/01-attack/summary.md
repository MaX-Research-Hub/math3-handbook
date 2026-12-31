---
title: Riepilogo
source: content/D11-olympiad-combinatorics/01-attack/summary.md
source_hash: "14d276fb"
translator: agent
reviewed_by: ""
---

- Leggi un problema lentamente e scrivi che cosa è dato, che cosa è richiesto e che forma ha la risposta. Il rompicapo della stretta di mano (@prop:atk-handshake) si risolve con questa lettura: la stima sulle risposte obbliga ad avere l'elenco $0, 1, \dots, 2n$, le risposte estreme formano una coppia e un'induzione elimina quella coppia.
- Calcola i casi piccoli, mettili in una tabella e annota ogni osservazione. La tabella del problema di Giuseppe dà la congettura $J(2^m + l) = 2l + 1$.
- Una tabella non è una dimostrazione. Le regioni di un disco tagliate dalle corde tra $n$ punti iniziano con $1, 2, 4, 8, 16$ e poi continuano con $31$, non $32$. Una condizione come «mai tre corde per uno stesso punto» può essere necessaria perché la risposta sia una funzione di $n$.
- Una ricorrenza trovata nella struttura del problema trasforma una congettura in una dimostrazione. Nel problema di Giuseppe, un giro del cerchio dimezza le persone (@lem:atk-josephus-rec, @prop:atk-josephus). Nel problema della bilancia dell'IMO 2011 il peso più grande sulla bilancia decide (@lem:atk-heaviest), e il peso più leggero può essere aggiunto in $2n - 1$ modi, quindi $f(n) = 1 \cdot 3 \cdots (2n - 1)$ (@prop:atk-balance).
- Cambia il problema. Ragiona a ritroso dal risultato finale, come nel gioco del 100. Conta il complementare, come per le stringhe con due 1 consecutivi. Traduci in un conteggio, come per i prodotti di interi consecutivi (@prop:atk-consecutive-product). Aggiungi o togli una condizione per vedere che effetto ha.
- Un enunciato più generale può essere più facile da dimostrare. La stima $1 + \frac14 + \dots + \frac{1}{n^2} \le 2 - \frac{1}{n}$ si dimostra per induzione, mentre la stima con 2 no (@prop:atk-inverse-squares). $m$ corde qualsiasi con $c$ intersezioni, senza mai tre corde per uno stesso punto, dividono il disco in $1 + m + c$ regioni (@lem:atk-chords), e quindi $n$ punti su una circonferenza danno $1 + \binom{n}{2} + \binom{n}{4}$ regioni (@prop:atk-circle-regions).
- Una soluzione scritta enuncia prima la risposta, dimostra che la risposta funziona e dimostra che nient'altro funziona (@prop:atk-equal-split). Ogni passo ha la sua motivazione sulla pagina.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $J(n)$ | la persona che resta nel problema di Giuseppe con $n$ persone | @sec:atk-small-cases |
| $R(n)$ | il numero di regioni di un disco tagliato dalle corde tra $n$ punti in posizione generale sulla sua circonferenza | @sec:atk-small-cases |
