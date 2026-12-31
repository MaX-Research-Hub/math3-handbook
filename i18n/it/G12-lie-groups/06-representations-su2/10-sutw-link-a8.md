---
title: Gruppi finiti di rotazioni
source: content/G12-lie-groups/06-representations-su2/10-sutw-link-a8.md
source_hash: "33ed62c4"
translator: agent
reviewed_by: ""
---

Un gruppo finito $G$ di rotazioni agisce su ogni $V_{2l}$, e rispetto a $G$ questo spazio può decomporre. L'A8 ha il metodo: caratteri dei gruppi finiti. Le Sezioni da 6.1 a 6.9 non usano questa sezione.

## Le rotazioni di un cubo {#sec:sutw-link-a8-cube link=A8}

Il gruppo $G$ delle rotazioni di un cubo ha $24$ elementi: l'identità, $6$ rotazioni di $90^\circ$, $8$ rotazioni di $120^\circ$ e $3 + 6 = 9$ rotazioni di $180^\circ$, rispetto ad assi per facce e per spigoli. Per l'@eq:sutw-character-so3 i caratteri sono

| | $0^\circ$ | $90^\circ$ | $120^\circ$ | $180^\circ$ | media di $\chi^2$ |
| --- | --- | --- | --- | --- | --- |
| numero di rotazioni | $1$ | $6$ | $8$ | $9$ | |
| $V_2$ | $3$ | $1$ | $0$ | $-1$ | $1$ |
| $V_4$ | $5$ | $-1$ | $-1$ | $1$ | $2$ |
| $V_6$ | $7$ | $-1$ | $1$ | $-1$ | $3$ |
| $V_8$ | $9$ | $1$ | $0$ | $1$ | $4$ |

Per il @cor:chor-multiplicity la media di $\chi^2$ è la somma dei quadrati delle molteplicità. Per i valori $1$, $2$, $3$ questa somma dà il numero di parti, e tutte le parti sono diverse. Quindi $V_2$, come $V_0$, resta irriducibile (@thm:chor-irreducibility), $V_4$ ha due parti e $V_6$ ne ha tre. Le parti di $V_4 = \mathcal{H}_2$ sono lo spazio generato da $x^2 - y^2$ e $y^2 - z^2$ e lo spazio generato da $xy$, $yz$ e $zx$, quindi $5 = 2 + 3$.

Per $V_8$ il valore $4$ può significare quattro parti diverse oppure una parte ripetuta due volte. La media di $\chi$ è la dimensione dello spazio dei vettori invarianti. Per $V_8$ è $\frac{1}{24}(9 + 6 + 0 + 9) = 1$, quindi una parte ha molteplicità $1$, e ci sono quattro parti diverse. Il vettore invariante in $V_8 = \mathcal{H}_4$ è
$$ x^4 + y^4 + z^4 - \tfrac35(x^2 + y^2 + z^2)^2 , $$ {#eq:sutw-cube}
il primo polinomio armonico dopo le costanti che conserva la simmetria del cubo (@fig:sutw-cube).

::: figure fig:sutw-cube {fig=g12-sutw-cube width=0.85}
Il polinomio armonico @eq:sutw-cube sulla sfera. È positivo nella regione ombreggiata, attorno alle sei direzioni delle facce del cubo. A destra: la superficie la cui distanza dal centro è $1$ più un multiplo del valore.
:::

I $21$ coefficienti della legge elastica sono $V_8 \oplus 2V_4 \oplus 2V_0$ (@exr:sutw-elastic-law). Lo spazio dei vettori invarianti ha dimensione $1 + 0 + 2 = 3$. Quindi un cristallo con la simmetria del cubo richiede tre numeri, e un materiale senza una direzione preferita ne richiede due.

## L'icosaedro {#sec:sutw-link-a8-icosahedron link=A8}

Le rotazioni di un icosaedro formano un gruppo di $60$ elementi: l'identità, $12$ rotazioni di $72^\circ$, $12$ di $144^\circ$, $20$ di $120^\circ$ e $15$ di $180^\circ$. La media di $\chi_{2l}$ dà la dimensione dello spazio dei vettori invarianti in $V_{2l}$. Per $l \ge 1$ è $0$ fino a $l = 5$, e i primi spazi con un vettore invariante sono $V_{12}$, $V_{20}$, $V_{24}$, $V_{30}$, $V_{32}$ e $V_{36}$.

I $V_m$ dispari necessitano di sottogruppi di $SU(2)$. L'controimmagine in $SU(2)$ del gruppo del cubo ha $48$ elementi. Contiene $-1$, che agisce su $V_m$ come $(-1)^m$. Quindi non fissa alcun vettore $v \ne 0$ in $V_m$ per $m$ dispari.

::: check chk:sutw-link-a8
1. Scomponi $V_4$ rispetto al gruppo delle $4$ rotazioni attorno all'asse $z$ di multipli di $90^\circ$.
2. Calcola la riga di $V_{10}$ nella tabella del cubo. Quante parti può avere $V_{10}$?
3. Calcola la media di $\chi_{12}$ sul gruppo dell'icosaedro.
:::
