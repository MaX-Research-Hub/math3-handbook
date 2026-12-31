---
title: "Collegamento: gli elementi invertibili come gruppo"
source: content/T1-elementary-number-theory/01-integers-mod-n/08-zn-link-groups.md
source_hash: "64c3cd19"
translator: agent
reviewed_by: ""
---

I risultati di questo capitolo hanno una forma breve nel linguaggio dei gruppi. Questa sezione la dà per i lettori di A3. Il resto del volume non ne dipende, e ogni capitolo successivo dimostra ciò di cui ha bisogno con le congruenze.

## Gli elementi invertibili come gruppo {#sec:zn-units-group link=A3}

Per la @prop:zn-units-closed, il prodotto di due elementi invertibili modulo $n$ è invertibile, 1 è invertibile e ogni elemento invertibile ha un inverso che è invertibile. Il prodotto è associativo e commutativo. Quindi $(\mathbb{Z}/n\mathbb{Z})^{\times}$ con la moltiplicazione è un [[abelian-group|gruppo abeliano]] con $\varphi(n)$ elementi, il [[group-of-units|gruppo degli elementi invertibili]] di $\mathbb{Z}/n\mathbb{Z}$. A3 scrive $U(n)$ per esso e $\mathbb{Z}/n$ per $\mathbb{Z}/n\mathbb{Z}$ con l'addizione, che è pure un [[group|gruppo]].

Diversi risultati del capitolo sono casi di fatti generali sui gruppi.

- La @prop:zn-reduced-scale dice che $x \mapsto ax$ permuta gli elementi del gruppo. Questo vale in ogni gruppo, ed è per questo che ogni riga della tavola di gruppo contiene ogni elemento una volta sola.
- Il teorema di Eulero dice che $a^{\varphi(n)} = 1$ per ogni $a$ in un gruppo di ordine $\varphi(n)$. In A3, il teorema di Lagrange sui sottogruppi mostra che l'[[order-of-element|ordine di un elemento]] divide l'ordine del gruppo, e quindi $g^{|G|} = e$ per ogni gruppo finito $G$. La dimostrazione della @prop:euler-theorem è la dimostrazione di questo per i gruppi abeliani.
- Per il @thm:zn-crt-map, l'applicazione $\rho$ manda gli elementi invertibili in coppie di elementi invertibili e conserva i prodotti. Quindi è un [[group-isomorphism|isomorfismo di gruppi]] da $(\mathbb{Z}/mn\mathbb{Z})^{\times}$ al gruppo prodotto $(\mathbb{Z}/m\mathbb{Z})^{\times} \times (\mathbb{Z}/n\mathbb{Z})^{\times}$ quando $\gcd(m, n) = 1$.
- La dimostrazione con le coppie del teorema di Wilson funziona in ogni gruppo abeliano finito: il prodotto di tutti gli elementi è uguale al prodotto degli elementi $g$ con $g^2 = e$. L'@exr:zn-product-of-units e l'@exr:zn-gauss-product trovano questo prodotto per i gruppi $(\mathbb{Z}/n\mathbb{Z})^{\times}$.

I due nomi non indicano due argomenti distinti. La teoria dei numeri pone domande sugli interi, e la teoria dei gruppi dà le parole per la loro struttura. Il Capitolo 2 chiede quando $(\mathbb{Z}/n\mathbb{Z})^{\times}$ è un gruppo ciclico, cioè quando un elemento invertibile ha tutti gli elementi invertibili come sue potenze. La risposta, il teorema sulle radici primitive, è un enunciato su questo gruppo e sugli interi insieme.
