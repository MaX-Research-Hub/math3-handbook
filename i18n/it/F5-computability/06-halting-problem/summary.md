---
title: Riepilogo
source: content/F5-computability/06-halting-problem/summary.md
source_hash: "55771278"
translator: agent
reviewed_by: ""
---

- Un indice di una funzione calcolabile $f$ è un numero $e$ tale che $\varphi^{(k)}_e = f$, e $W_e$ è il dominio di $\varphi_e$ (@def:halt-index, @fig:halt-numbering). Il lemma di riempimento fornisce una funzione $\operatorname{pad}$ ricorsiva primitiva con $\varphi_{\operatorname{pad}(e)} = \varphi_e$ e $\operatorname{pad}(e) > e$, quindi ogni funzione calcolabile ha infiniti indici (@prop:halt-padding).
- La funzione universale $\Phi_k(e, x) \simeq \varphi^{(k)}_e(x)$ è calcolabile (@def:halt-universal, @thm:halt-universal). L'interprete mantiene i registri in $G = 2^{R_0} 3^{R_1} 5^{R_2} \cdots$ ed esegue un giro per ogni passo dell'esecuzione (@alg:halt-universal, @fig:halt-universal, @fig:halt-universal-trace).
- Il teorema s-m-n: una funzione $s^m_n$ ricorsiva primitiva fissa i primi $m$ ingressi di un programma, $\varphi^{(n)}_{s^m_n(e, a)}(y) \simeq \varphi^{(m + n)}_e(a, y)$ (@thm:halt-smn, @alg:halt-smn, @fig:halt-smn).
- L'insieme di arresto $K = \{ e : \varphi_e(e) \downarrow \}$ non è decidibile, per il ragionamento diagonale, e nemmeno lo è $K_0 = \{ \pi(e, x) : \varphi_e(x) \downarrow \}$, per la prima riduzione del volume (@def:halt-halting-set, @thm:halt-halting, @prop:halt-pairs, @fig:halt-opening, @fig:halt-diagonal).
- Nessuna funzione calcolabile totale limita i tempi di esecuzione su $K$ (@prop:halt-time-bound). La funzione dell'alacre castoro $\Sigma$ prima o poi supera ogni funzione calcolabile totale (@thm:halt-busy-beaver, @fig:halt-busy-beaver). Alcune funzioni calcolabili parziali non hanno alcuna estensione calcolabile totale (@thm:halt-no-extension).
- L'esecuzione intrecciata fa avanzare tutte le esecuzioni a turno, quindi un programma elenca $W_e$ e $K$, benché nessun programma decida $K$ (@alg:halt-dovetail, @prop:halt-dovetail, @fig:halt-dovetail).
- I compilatori e gli assistenti di dimostrazione accettano alcuni programmi e rifiutano o lasciano aperti gli altri; il problema di Collatz è una questione di arresto ancora aperta (@fig:halt-collatz).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $W_e$ | il dominio di $\varphi_e$, l'insieme degli ingressi su cui $P_e$ si ferma | @sec:halt-indices |
| $\operatorname{pad}(e)$ | il numero di $P_e$ seguito da un $\mathrm{halt}$, un indice della stessa funzione | @sec:halt-indices |
| $\Phi_k(e, x)$ | la funzione universale di $k$ argomenti, $\varphi^{(k)}_e(x)$ | @sec:halt-universal |
| $\Phi(e, x)$ | la funzione universale di un argomento, $\Phi_1(e, x)$ | @sec:halt-universal |
| $s^m_n(e, a)$ | il numero di $P_e$ con i suoi primi $m$ ingressi fissati a $a$ | @sec:halt-smn |
| $K$ | l'insieme di arresto, i numeri $e$ con $\varphi_e(e)$ definito | @sec:halt-halting |
| $K_0$ | l'insieme di arresto per le coppie, i numeri $\pi(e, x)$ con $\varphi_e(x)$ definito | @sec:halt-halting |
