---
title: Riepilogo
source: content/N5-complex-analysis/08-harmonic/summary.md
source_hash: "7c93f9a7"
translator: agent
reviewed_by: ""
---

- La parte reale di una funzione olomorfa è armonica. Su una regione semplicemente connessa ogni funzione armonica è la parte reale di una funzione olomorfa, quindi ammette un coniugato armonico (@thm:harm-real-part, @thm:harm-conjugate-exists).
- Una funzione armonica è la media dei suoi valori su ogni circonferenza della sua regione (@thm:harm-mean-value). Perciò non ha massimi né minimi interni a meno che non sia costante, e il problema di Dirichlet su una regione limitata ha al più una soluzione (@thm:harm-maximum, @cor:harm-uniqueness).
- Il nucleo di Poisson $P_r(t) = \frac{1 - r^2}{1 - 2r \cos t + r^2}$ è positivo, ha media $1$ e si concentra in $t = 0$ per $r \to 1$ (@prop:harm-kernel-properties).
- Una funzione armonica in un intorno del disco chiuso è l'integrale di Poisson dei suoi valori al bordo (@thm:harm-poisson-formula). Per ogni $g$ continua l'integrale di Poisson risolve il problema di Dirichlet nel disco (@thm:harm-dirichlet-disc) e la formula di Schwarz fornisce la funzione olomorfa di parte reale $g$ (@prop:harm-schwarz-formula).
- L'@alg:harm-poisson calcola l'integrale di Poisson con il metodo dei trapezi e l'@alg:harm-relax risolve il problema discreto per rilassamento su una griglia.
- La disuguaglianza di Harnack stima una funzione armonica positiva su un disco con il suo valore nel centro (@thm:harm-harnack). Porta al teorema di Liouville per le funzioni armoniche e al principio di Harnack per le successioni crescenti (@cor:harm-liouville, @thm:harm-harnack-principle).
- Una funzione continua con la proprietà del valor medio è armonica (@thm:harm-mean-value-converse). Grazie a ciò, una funzione armonica che vale $0$ su un segmento dell'asse reale e una funzione olomorfa reale su di esso si estendono al di là per riflessione (@thm:harm-schwarz-reflection).
- Le funzioni armoniche descrivono il calore stazionario, l'elettrostatica e il flusso ideale. Un potenziale complesso $\Phi$ fornisce la velocità $\overline{\Phi'}$ (@def:harm-complex-potential) e il problema di Dirichlet nel semipiano ha come nucleo di Poisson $Q_y$ (@prop:harm-half-plane).
