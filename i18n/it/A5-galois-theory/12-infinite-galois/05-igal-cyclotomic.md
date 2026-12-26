---
title: Torri ciclotomiche
source: content/A5-galois-theory/12-infinite-galois/05-igal-cyclotomic.md
source_hash: "1065c7fc"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 ha trovato $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$ per ogni $n$. Mettendo insieme i vari livelli si ottengono i primi gruppi di Galois infiniti su $\mathbb{Q}$. Sono i gruppi degli elementi invertibili degli anelli della @sec:igal-limits.

## La torre delle radici dell'unità di ordine potenza di $p$

Fissiamo un primo $p$ e poniamo $\zeta_{p^k} = e^{2\pi i/p^k}$. Allora $\zeta_{p^{k+1}}^p = \zeta_{p^k}$, quindi i campi $\mathbb{Q}(\zeta_p) \subseteq \mathbb{Q}(\zeta_{p^2}) \subseteq \cdots$ formano una catena. La loro unione $\mathbb{Q}(\zeta_{p^\infty})$ è generata da tutte le radici dell'unità di ordine potenza di $p$.

 Allo stesso modo, sia $\mathbb{Q}^{\mathrm{ab}}$ il campo generato su $\mathbb{Q}$ da tutte le radici dell'unità, cioè l'unione di tutti i $\mathbb{Q}(\zeta_n)$. Entrambi i campi sono di Galois su $\mathbb{Q}$: ogni elemento appartiene a un qualche $\mathbb{Q}(\zeta_n)$, che è di Galois. Entrambi sono numerabili, quindi si applica il @thm:igal-fundamental.

::: theorem thm:igal-cyclotomic (Gruppi di Galois delle torri ciclotomiche) {lean="none: Mathlib has no maximal abelian extension of Q and no Galois groups of infinite cyclotomic towers"}
1. Per $\sigma \in \operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q})$ sia $a_n \in (\mathbb{Z}/n)^\times$ la classe tale che $\sigma(\zeta_n) = \zeta_n^{a_n}$. Allora $\sigma \mapsto (a_n)_n$ è un isomorfismo
$$ \operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \to \widehat{\mathbb{Z}}^\times = \varprojlim (\mathbb{Z}/n)^\times . $$
2. Allo stesso modo, $\sigma \mapsto (a_{p^k})_k$ è un isomorfismo $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q}) \to \mathbb{Z}_p^\times$.
:::

::: proof
1. Ogni sottoestensione finita di $\mathbb{Q}^{\mathrm{ab}}$ è generata da un numero finito di elementi, quindi è contenuta in un qualche $\mathbb{Q}(\zeta_n)$. Una famiglia compatibile sui campi $\mathbb{Q}(\zeta_n)$ è quindi compatibile su tutto $\mathcal{E}$. Per il @thm:igal-galois-limit basta quindi descrivere le famiglie $(\sigma_n)$ con $\sigma_n \in \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$.

Per il @thm:cycl-galois-group, $\sigma_n(\zeta_n) = \zeta_n^{a_n}$ per un opportuno $a_n \in (\mathbb{Z}/n)^\times$. Sia $m \mid n$. Allora $\zeta_m = \zeta_n^{n/m}$, quindi $\sigma_n(\zeta_m) = \zeta_n^{a_n n/m} = \zeta_m^{a_n}$. Dunque $\sigma_n$ si restringe a $\sigma_m$ esattamente quando $a_n \equiv a_m \pmod m$. Le famiglie compatibili di elementi invertibili sono gli elementi invertibili di $\widehat{\mathbb{Z}}$, poiché gli inversi formano anch'essi una famiglia compatibile.

2. Lo stesso ragionamento funziona lungo la catena $\mathbb{Q}(\zeta_{p^k})$.
:::

L'applicazione $\sigma \mapsto (a_n)$ si chiama carattere ciclotomico. Il coniugio complesso manda ogni $\zeta_n$ in $\zeta_n^{-1}$, quindi è l'elemento $-1$.

Il nome $\mathbb{Q}^{\mathrm{ab}}$ deriva dal teorema di Kronecker-Weber (@thm:cycl-kronecker-weber). Ogni estensione abeliana finita di $\mathbb{Q}$ contenuta in $\mathbb{C}$ è contenuta in un qualche $\mathbb{Q}(\zeta_n)$. Quindi $\mathbb{Q}^{\mathrm{ab}}$ è l'**estensione abeliana massimale** di $\mathbb{Q}$: l'unione di tutte le estensioni abeliane finite di $\mathbb{Q}$ in $\mathbb{C}$. Il suo gruppo di Galois $\widehat{\mathbb{Z}}^\times \cong \prod_\ell \mathbb{Z}_\ell^\times$ è abeliano, come deve essere.

## Gli elementi invertibili degli interi p-adici

La struttura di $(\mathbb{Z}/p^k)^\times$ è nota da A3 (@prop:fab-units-structure). Per un primo dispari $p$ è ciclica di ordine $(p - 1)p^{k-1}$. Per $p = 3$ il numero 2 la genera a ogni livello: il suo ordine modulo $3^k$ è $2 \cdot 3^{k-1}$, come verifica il test fino a $k = 8$. Quindi le potenze di $\sigma_2$, con $\sigma_2(\zeta_{3^k}) = \zeta_{3^k}^2$, sono dense in $\operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$.

Gli elementi $x \equiv 1 \pmod 3$ formano un sottogruppo chiuso $1 + 3\mathbb{Z}_3$ di indice 2, il kernel della riduzione a $(\mathbb{Z}/3)^\times$. Modulo $3^k$ è generato da $4 = 1 + 3$, di ordine $3^{k-1}$. Quindi $\mathbb{Z}_3^\times = \{\pm 1\} \times (1 + 3\mathbb{Z}_3)$. L'applicazione $a \mapsto 4^a$ sui resti si estende a un isomorfismo $\mathbb{Z}_3 \to 1 + 3\mathbb{Z}_3$ (@exr:igal-units-3).

Per $p = 2$ il gruppo $(\mathbb{Z}/2^k)^\times$ è $\{\pm 1\} \times \langle 5\rangle$ per $k \geq 3$, con 5 di ordine $2^{k-2}$. Quindi $\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$ (@exr:igal-units-2).

## La $\mathbb{Z}_3$-estensione ciclotomica

Per il @thm:igal-fundamental i sottogruppi chiusi di $\mathbb{Z}_3^\times$ danno i sottocampi di $\mathbb{Q}(\zeta_{3^\infty})$. Sia $L = \mathbb{Q}(\zeta_{3^\infty})$. Il sottogruppo $\{\pm 1\}$, generato dal coniugio complesso, è finito e quindi chiuso (@exr:igal-finite-closed). Il suo campo fisso è il sottocampo reale $F = L \cap \mathbb{R}$. È l'unione dei campi $\mathbb{Q}(\cos(2\pi/3^k))$, di grado $\varphi(3^k)/2 = 3^{k-1}$ su $\mathbb{Q}$. Il suo gruppo è
$$ \operatorname{Gal}(F/\mathbb{Q}) \cong \mathbb{Z}_3^\times/\{\pm 1\} \cong 1 + 3\mathbb{Z}_3 \cong \mathbb{Z}_3 . $$
Diamo a $\mathbb{Z}_3$ la topologia trasportata da $\operatorname{Gal}(F/\mathbb{Q})$ tramite $a \mapsto 4^a$. I suoi aperti di base sono le classi laterali $a + 3^k\mathbb{Z}_3$. I sottogruppi chiusi di $\mathbb{Z}_3$ sono $\{0\}$ e i $3^k\mathbb{Z}_3$ (@exr:igal-units-3). Quindi i sottocampi di $F$ sono $F$ e un campo di grado $3^k$ per ogni $k$, in un'unica catena (@fig:igal-zeta3-tower). Il campo $F$ è la $\mathbb{Z}_3$-estensione ciclotomica di $\mathbb{Q}$.

::: figure fig:igal-zeta3-tower {fig=a5-igal-zeta3-tower width=0.95}
La torre $\mathbb{Q}(\zeta_{3^\infty})$. Colonna destra: $\mathbb{Q}(\zeta_3) \subset \mathbb{Q}(\zeta_9) \subset \mathbb{Q}(\zeta_{27}) \subset \cdots$, di gradi $2, 6, 18$ su $\mathbb{Q}$. Colonna sinistra: i sottocampi reali $\mathbb{Q} \subset \mathbb{Q}(\cos\frac{2\pi}{9}) \subset \mathbb{Q}(\cos\frac{2\pi}{27}) \subset \cdots$, di gradi $1, 3, 9$. Le loro unioni $F$ e $\mathbb{Q}(\zeta_{3^\infty})$ stanno in cima. I passi verticali hanno grado 3 e quelli orizzontali grado 2. La colonna sinistra è il campo fisso di $\{\pm 1\}$, con gruppo $\mathbb{Z}_3$.
:::

::: check chk:igal-cyclotomic
1. Quale elemento di $\mathbb{Z}_5^\times$ è il coniugio complesso su $\mathbb{Q}(\zeta_{5^\infty})$? Scrivi il suo valore fino al livello $5^3$.
2. Trova l'ordine di 2 modulo 9 e modulo 27.
3. Qual è il grado di $\mathbb{Q}(\cos(2\pi/81))$ su $\mathbb{Q}$?
:::
