---
title: Gruppi non abeliani
source: content/N8-fourier-analysis/09-finite-abelian-groups/08-fagr-link-a8.md
source_hash: "4a2a2527"
translator: agent
reviewed_by: ""
---

Se hai letto A8, *Rappresentazioni dei gruppi finiti*, conosci una trasformata di Fourier per ogni gruppo finito.

## Matrici di dimensione uno {#sec:fagr-a8-link link=A8}

Sia $G$ un gruppo finito, non necessariamente abeliano, scritto come prodotto. Un carattere di $G$ a valori di modulo $1$ vede solo una parte del gruppo: $\chi(xy) = \chi(yx)$, quindi $\chi$ non distingue $xy$ da $yx$. A8 sostituisce i numeri $\chi(x)$ con matrici. La sua trasformata di Fourier (@def:msk-fourier) è
$$ \hat f(\rho) = \sum_{x \in G} f(x) \rho(x) $$
per ogni rappresentazione irriducibile $\rho$ di $G$, e si ricostruisce $f$ con il @thm:chor-fourier-inversion come una somma di tracce, con la dimensione $d_\rho$ delle matrici come fattore. Quella dimostrazione usa le relazioni di ortogonalità del @thm:chor-orthogonality. Per i caratteri di dimensione uno coincidono con il nostro @thm:fagr-orthogonality.

Sia $G$ abeliano. Allora tutte le rappresentazioni irriducibili hanno $d_\rho = 1$ e sono i caratteri $\rho \in \hat G$. La trasformata di A8 non ha coniugato né fattore $\frac{1}{|G|}$, quindi
$$ \hat f(\rho) \text{ in A8} \; = \; |G| \, \hat f(\overline{\rho}) \text{ nella Sezione 9.3.} $$ {#eq:fagr-a8}
La formula di inversione di A8 diventa $f(x) = \frac{1}{|G|} \sum_\rho \rho(x^{-1}) \sum_y f(y) \rho(y)$. Ponendo $\chi = \overline{\rho}$ vale $\rho(x^{-1}) = \chi(x)$ e, per l'@eq:fagr-a8, questa coincide con l'@eq:fagr-inversion. Nello stesso modo, la sua seconda formula è l'identità di Plancherel. Qui il numero dei caratteri è $|G|$ perché $\sum_\rho d_\rho^2 = |G|$ e ogni $d_\rho$ vale $1$.
