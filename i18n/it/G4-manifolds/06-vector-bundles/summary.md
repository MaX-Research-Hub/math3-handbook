---
title: Riepilogo
source: content/G4-manifolds/06-vector-bundles/summary.md
source_hash: "b7f85eaa"
translator: agent
reviewed_by: ""
---

- Il cilindro $E_0$ e il nastro di Möbius $E_1$ sono fibrati in rette su $S^1$. Il cilindro ammette una sezione senza zeri, mentre ogni sezione del nastro ha uno zero (@ex:vbd-mobius-section). Il fibrato tangente $TS^1$ è il cilindro.
- Un fibrato vettoriale di rango $k$ è un'applicazione liscia $\pi \colon E \to M$ le cui fibre sono spazi vettoriali di dimensione $k$, e che su aperti piccoli è un prodotto, grazie alle banalizzazioni locali (@def:vbd-vector-bundle, @def:vbd-trivialization).
- Due banalizzazioni differiscono per una funzione di transizione a valori in $\mathrm{GL}(k, \mathbb{R})$ (@def:vbd-transition). Le funzioni di transizione soddisfano la condizione di cociclo, e ogni cociclo viene da un fibrato (@thm:vbd-cocycle). Il nastro di Möbius viene dal cociclo $\pm 1$ su due archi (@prop:vbd-mobius). Per $TM$ le funzioni di transizione sono le matrici jacobiane dei cambi di carta.
- Un omomorfismo di fibrati che è un isomorfismo su ogni fibra è un isomorfismo di fibrati (@lem:vbd-fibrewise-iso).
- Un riferimento locale è una famiglia di $k$ sezioni che costituisce una base di ogni fibra (@def:vbd-frame). Un fibrato è banale esattamente quando ammette un riferimento globale (@thm:vbd-frame-trivial). La circonferenza, il toro e $S^3$ sono parallelizzabili (@prop:vbd-ts3-trivial), mentre $S^2$ non lo è (@thm:vbd-ts2-nontrivial).
- Somme di Whitney, duali, prodotti tensoriali, fibrati Hom e pullback si costruiscono fibra per fibra, con le operazioni corrispondenti sulle funzioni di transizione (@def:vbd-whitney-sum, @def:vbd-pullback). Ogni fibrato ammette una metrica di fibrato @eq:vbd-bundle-metric. Il fibrato $TS^2 \oplus \varepsilon^1$ è banale, benché $TS^2$ non lo sia (@prop:vbd-ts2-sum).
- Il fibrato normale di una sottovarietà di $\mathbb{R}^n$ è un sottofibrato tale che $TM \oplus NM$ è banale (@def:vbd-normal-bundle, @prop:vbd-normal-subbundle). Il fibrato normale di $S^2$ è banale, mentre quello della circonferenza centrale di una superficie di Möbius è il nastro di Möbius (@ex:vbd-mobius-core).
- Per una sottovarietà compatta $M$ di $\mathbb{R}^n$ e per $\varepsilon$ piccolo, l'applicazione $(p, v) \mapsto p + v$ è un diffeomorfismo dai vettori normali di lunghezza minore di $\varepsilon$ all'$\varepsilon$-intorno di $M$ (@thm:vbd-tubular). Il tubo attorno a una curva chiusa in $\mathbb{R}^3$ è un toro pieno.
- Il fibrato tautologico $\gamma^1_n$ su $\mathbb{R}P^n$ ha la retta $[\mathbf{x}]$ come fibra sopra $[\mathbf{x}]$ (@def:vbd-tautological). Non è banale (@prop:vbd-tautological-nontrivial), e $\gamma^1_1$ è il nastro di Möbius (@prop:vbd-tautological-mobius).
- Un fibrato su $S^2$ è incollato da due prodotti mediante una funzione di incollamento, un laccio di matrici invertibili sull'equatore (@def:vbd-clutching). Il numero di avvolgimento della prima colonna non cambia per deformazione (@lem:vbd-winding-homotopy). La funzione di incollamento di $TS^2$ compie due giri (@prop:vbd-clutching-degree), e questo dimostra che $TS^2$ non è banale.
- Ogni fibrato in rette su $S^1$ è il cilindro o il nastro di Möbius, distinti dal prodotto dei segni delle loro funzioni di transizione (@thm:vbd-line-bundles-circle).
- Al computer, la condizione di cociclo per $TS^2$ vale entro circa $10^{-14}$ in punti casuali (@alg:vbd-cocycle), e una somma di passi angolari determina il numero di avvolgimento $2$ della funzione di incollamento di $TS^2$ (@alg:vbd-clutching).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $g_{\alpha\beta}$ | la funzione di transizione di due banalizzazioni locali di un fibrato vettoriale | @sec:vbd-definition |
| $\Gamma(E)$ | lo spazio vettoriale delle sezioni lisce di un fibrato vettoriale $E$ | @sec:vbd-sections |
| $\varepsilon^k$ | il fibrato banale $M \times \mathbb{R}^k$ | @sec:vbd-sections |
| $f^*E$ | il pullback di un fibrato vettoriale $E$ con un'applicazione liscia $f$ | @sec:vbd-constructions |
| $NM$ | il fibrato normale di una sottovarietà $M$ di $\mathbb{R}^n$ | @sec:vbd-normal |
| $N_pM$ | lo spazio normale di $M$ in $p$, il complementare ortogonale di $T_pM$ | @sec:vbd-normal |
| $\gamma^1_n$ | il fibrato in rette tautologico su $\mathbb{R}P^n$ | @sec:vbd-tautological |
| $\gamma^k(\mathbb{R}^n)$ | il fibrato tautologico sulla grassmanniana $\mathrm{Gr}(k, \mathbb{R}^n)$ | @sec:vbd-tautological |
| $E_c$ | il fibrato su $S^2$ con funzione di incollamento $c$ | @sec:vbd-clutching |
