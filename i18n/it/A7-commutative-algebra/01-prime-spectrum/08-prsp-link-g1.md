---
title: "Collegamento: spazi topologici"
source: content/A7-commutative-algebra/01-prime-spectrum/08-prsp-link-g1.md
source_hash: "b38af075"
translator: agent
reviewed_by: ""
---

Le Sezioni da 1.3 a 1.6 hanno definito alcune parole di topologia. Un lettore che conosce G1 può collocare gli spettri tra gli spazi di quel libro. Per quasi tutte le proprietà di separazione, tranne $T_0$, gli spettri non somigliano agli spazi metrici dell'analisi. I capitoli successivi non dipendono da questa sezione.

## Gli spettri tra gli spazi topologici {#sec:prsp-link-g1-spaces link=G1}

G1 definisce uno [[topological-space|spazio topologico]] tramite i suoi aperti (@def:tsp-topology), e gli insiemi chiusi come loro complementari (@def:tsp-closed). Le nostre tre regole per gli insiemi chiusi sono gli stessi assiomi, passando ai complementari, e la nostra chiusura è quella della @def:tsp-closure. Gli insiemi $D(f)$ formano una [[topology-basis|base]] nel senso della @def:tsp-basis, per l'@eq:prsp-basic-meet. Un omomorfismo di anelli induce una [[top-continuous-map|applicazione continua]] tra spettri per la @prop:prsp-functorial.

G1 chiama uno spazio [[top-compact-space|compatto]] quando ogni ricoprimento aperto ha un sottoricoprimento finito, senza alcun assioma di separazione (@def:tcpt-compact). In questo senso la @prop:prsp-quasi-compact afferma che $\operatorname{Spec} A$ è compatto. I libri di algebra dicono spesso quasicompatto, poiché Bourbaki riserva il termine compatto agli spazi di Hausdorff.

Gli assiomi di separazione mostrano quanto uno spettro si discosti da uno spazio metrico.

- $\operatorname{Spec} A$ è uno [[t0-space|spazio $T_0$]] (@def:sax-t0). Se $\mathfrak{p} \ne \mathfrak{q}$, uno non è contenuto nell'altro, diciamo $\mathfrak{p} \not\subseteq \mathfrak{q}$. Allora $\mathfrak{q} \notin V(\mathfrak{p})$, quindi l'aperto $\operatorname{Spec} A \setminus V(\mathfrak{p})$ contiene $\mathfrak{q}$ ma non $\mathfrak{p}$.
- $\operatorname{Spec} A$ è uno [[t1-space|spazio $T_1$]] (@def:sax-t1) esattamente quando ogni punto è chiuso, cioè quando ogni primo è massimale, o equivalentemente $\dim A \le 0$. Quindi $\operatorname{Spec}\mathbb{Z}$ non è $T_1$.
- $\operatorname{Spec} A$ è uno [[hausdorff-space|spazio di Hausdorff]] (@def:tcpt-hausdorff) esattamente quando ogni primo è massimale [@atiyahmacdonald1969, Capitolo 3, Esercizio 11]. In uno spazio di Hausdorff ogni sottoinsieme irriducibile è un punto solo, poiché due suoi punti avrebbero intorni aperti disgiunti. Quindi $\operatorname{Spec}\mathbb{Z}$, che è irriducibile e infinito, è ben lontano dall'essere uno spazio di Hausdorff.

Per la @prop:tcon-clopen, $X$ è uno [[top-connected-space|spazio connesso]] (@def:tcon-connected) esattamente quando $\emptyset$ e $X$ sono i suoi unici insiemi sia aperti sia chiusi. Questa è la condizione della @prop:prsp-idempotents. Uno spazio irriducibile è connesso, poiché una divisione in due chiusi non vuoti e disgiunti sarebbe un'unione di due chiusi diversi da $X$. Il viceversa non vale: i due assi formano uno spazio connesso che non è irriducibile.

G1 non ha un termine per gli spazi irriducibili, poiché uno spazio di Hausdorff irriducibile è un punto. La [[cofinite-topology|topologia cofinita]] su un insieme infinito è irriducibile, ed è la topologia dei punti chiusi di $\operatorname{Spec}\mathbb{C}[x]$. Lo spettro di $\mathbb{Z}_{(p)}$ nell'@exr:prsp-localization-image è lo [[sierpinski-space|spazio di Sierpiński]].

Quali spazi sono spettri? Uno spettro è quasicompatto e $T_0$. I suoi aperti quasicompatti formano una base e sono chiusi per intersezioni finite, e ogni chiuso irriducibile ha un punto generico. Hochster ha chiamato uno spazio con queste proprietà uno spazio spettrale. Nel 1969 dimostrò che queste proprietà sono sufficienti [@hochster1969]: uno spazio topologico è omeomorfo a $\operatorname{Spec} A$ per un opportuno anello $A$ esattamente quando è uno spazio spettrale. Enunciamo il risultato senza dimostrazione. L'@exr:prsp-hochster chiede l'implicazione facile. Quindi ogni spazio finito $T_0$, che è spettrale, è uno spettro.
