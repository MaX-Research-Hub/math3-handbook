---
title: Riepilogo
source: content/G17-geometric-group-theory/01-cayley-graphs/summary.md
source_hash: "3292befc"
translator: agent
reviewed_by: ""
---

- Due insiemi finiti di generatori di un gruppo danno metriche delle parole il cui rapporto è limitato (@prop:wmet-change-generators). $\mathbb{Z}^2$ ha $2n^2 + 2n + 1$ elementi di lunghezza al più $n$, e $F_2$ ne ha $2 \cdot 3^n - 1$ (@ex:wmet-first-balls).
- Il grafo di Cayley è uno spazio geodetico con un'azione di $G$ (@prop:wmet-cayley-geodesic). Un'azione libera e transitiva sui vertici lo riconosce (@thm:wmet-sabidussi).
- Il complesso di Cayley è il rivestimento universale del complesso di presentazione (@thm:wmet-cayley-complex).
- L'area di una parola conta i relatori che dimostrano che è $1$. La crescita della funzione di Dehn è un invariante del gruppo (@prop:wmet-dehn-invariant).
- Il problema della parola è risolubile esattamente quando una funzione calcolabile limita la funzione di Dehn (@thm:wmet-word-problem).
- I sottogruppi di indice finito in gruppi finitamente generati o finitamente presentati sono ancora dello stesso tipo (@thm:wmet-finite-index).
- In $H(\mathbb{Z})$ la lunghezza di $z^k$ cresce come $\sqrt{k}$ (@prop:wmet-heisenberg-centre), e in $BS(1, 2)$ l'elemento $a^{2^n}$ ha lunghezza al più $2n + 1$.
- La lunghezza nel gruppo del lampionaio è il numero delle lampade accese più il cammino più breve (@prop:wmet-lamplighter-length).
- I gruppi liberi e i gruppi di matrici intere sono residualmente finiti (@prop:wmet-free-residual, @prop:wmet-integer-matrices). I gruppi finitamente generati e residualmente finiti sono hopfiani (@thm:wmet-malcev), e quelli finitamente presentati hanno un problema della parola risolubile (@thm:wmet-mckinsey).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lvert g \rvert$, $\lvert g \rvert_S$ | la lunghezza di parola di $g$ rispetto ai generatori $S$ | @sec:wmet-length |
| $d(g, h)$ | la metrica delle parole, $\lvert g^{-1}h \rvert$ | @sec:wmet-length |
| $B(n)$ | la palla di raggio $n$ centrata in $1$ in un gruppo | @sec:wmet-length |
| $b(n)$ | il numero di elementi di $B(n)$ | @sec:wmet-length |
| $\mathrm{Cay}(G, S)$ | il grafo di Cayley di $G$ e $S$, con lati di lunghezza $1$ | @sec:wmet-graph |
| $\operatorname{Area}(w)$ | l'area di una parola $w$ che rappresenta $1$ | @sec:wmet-dehn |
| $\delta(n)$ | la funzione di Dehn di una presentazione finita | @sec:wmet-dehn |
| $f \preceq g$ | $f$ è al più $g$, a meno di costanti e di un termine lineare | @sec:wmet-dehn |
| $H(\mathbb{Z})$ | il gruppo di Heisenberg intero, con $z = [x, y]$ | @sec:wmet-gallery |
| $\Delta(n)$ | la distorsione di un sottogruppo | @sec:wmet-gallery |
| $L_2$ | il gruppo del lampionaio | @sec:wmet-gallery |
| $BS(m, n)$ | il gruppo di Baumslag-Solitar | @sec:wmet-gallery |
