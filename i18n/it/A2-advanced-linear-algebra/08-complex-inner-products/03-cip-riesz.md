---
title: La rappresentazione di Riesz
source: content/A2-advanced-linear-algebra/08-complex-inner-products/03-cip-riesz.md
source_hash: "6eb7b80b"
translator: agent
reviewed_by: ""
---

Fissiamo un vettore $u$ di uno spazio con prodotto scalare complesso $V$. L'applicazione $v \mapsto \langle u, v \rangle$ è lineare, perché il prodotto scalare è lineare nel secondo argomento. Quindi è un funzionale lineare su $V$, un elemento dello spazio duale $V^*$ del Capitolo 3 (@def:dual-space). Questa sezione dimostra che ogni funzionale lineare su uno spazio di dimensione finita ha questa forma, per un unico $u$. Quindi un funzionale diventa un vettore, e la sezione successiva usa questo fatto per definire l'aggiunta.

## Il teorema

::: theorem thm:cip-riesz (Rappresentazione di Riesz)
Sia $V$ uno spazio con prodotto scalare complesso di dimensione finita e sia $\varphi$ un funzionale lineare su $V$. Esiste un unico vettore $u$ in $V$ tale che
$$ \varphi(v) = \langle u, v \rangle \quad \text{per ogni } v \text{ in } V . $$
Se $e_1, \dots, e_n$ è una base ortonormale di $V$, allora $u = \overline{\varphi(e_1)}\,e_1 + \dots + \overline{\varphi(e_n)}\,e_n$.
:::

::: proof
Esistenza. Poniamo $u = \sum_k \overline{\varphi(e_k)}\,e_k$. Scriviamo $v = \sum_k \langle e_k, v \rangle e_k$ per l'@eq:cip-coordinates. Poiché $\varphi$ è lineare, $\varphi(v) = \sum_k \langle e_k, v \rangle\,\varphi(e_k)$. Il primo argomento è semilineare per l'@eq:cip-first-slot, quindi
$$ \langle u, v \rangle = \sum_{k=1}^{n} \overline{\overline{\varphi(e_k)}}\,\langle e_k, v \rangle = \sum_{k=1}^{n} \varphi(e_k)\,\langle e_k, v \rangle = \varphi(v) . $$
Unicità. Sia $\langle u, v \rangle = \langle u', v \rangle$ per ogni $v$. Allora $\langle u - u', v \rangle = 0$ per ogni $v$. Con $v = u - u'$ si ottiene $\lVert u - u' \rVert^2 = 0$, quindi $u = u'$.
:::

::: lean thm:cip-riesz
:::

Chiamiamo $u$ il **vettore di Riesz** di $\varphi$. I coniugati nella formula per $u$ derivano dal primo argomento. Per esempio, il funzionale $\varphi(z) = z_1 + iz_2$ su $\mathbb{C}^2$ ha vettore di Riesz $u = (1, -i)$, poiché $\langle u, z \rangle = \overline{1}\,z_1 + \overline{(-i)}\,z_2 = z_1 + iz_2$.

La parte di unicità è uno strumento che usiamo spesso: due vettori sono uguali quando hanno lo stesso prodotto scalare con ogni vettore.

## L'immagine

La @fig:cip-riesz mostra un esempio reale. Su $\mathbb{R}^2$ il funzionale $\varphi(x, y) = 2x + y$ ha vettore di Riesz $u = (2, 1)$. Gli insiemi dove $\varphi$ è costante sono rette, e il vettore di Riesz è perpendicolare a tutte. Per Cauchy-Schwarz, la sua lunghezza è il valore massimo di $|\varphi|$ sui versori.

::: figure fig:cip-riesz {fig=a2-cip-riesz width=0.8}
Il funzionale $\varphi(x, y) = 2x + y$ su $\mathbb{R}^2$. Le linee sottili sono gli insiemi dove $\varphi$ assume il valore scritto in cima a ciascuna linea. Il vettore di Riesz $u = (2, 1)$ (colorato) è perpendicolare alle linee. Il vettore $v = (1, 1.5)$ ha $\varphi(v) = 3.5$, e $\varphi(v)$ è $\lVert u \rVert$ volte la lunghezza della proiezione di $v$ sulla retta di $u$.
:::

L'immagine dà una formula per $u$ che non richiede una base. Sia $\varphi \neq 0$. Il suo nucleo ha dimensione $n - 1$ per il teorema del rango, quindi il complemento ortogonale del nucleo è una retta. Sia $w \neq 0$ un vettore su quella retta. Allora
$$ u = \frac{\overline{\varphi(w)}}{\lVert w \rVert^2}\,w . $$ {#eq:cip-riesz-kernel}
Entrambi i membri di $\varphi(v) = \langle u, v \rangle$ sono 0 su $\ker\varphi$, e coincidono in $v = w$. Ogni vettore è una somma di un vettore di $\ker\varphi$ e di un multiplo di $w$, quindi coincidono ovunque.

::: check chk:cip-riesz-c3
Trova il vettore di Riesz del funzionale $\varphi(z) = 2z_1 - iz_3$ su $\mathbb{C}^3$.
:::

## L'applicazione dai funzionali ai vettori

Scriviamo $u_\varphi$ per il vettore di Riesz di $\varphi$. Allora $u_{\varphi + \psi} = u_\varphi + u_\psi$, ma $u_{c\varphi} = \overline{c}\,u_\varphi$. L'applicazione $\varphi \mapsto u_\varphi$ è una biiezione semilineare da $V^*$ a $V$. Su $\mathbb{R}$ è un isomorfismo, ed è per questo che A1 poteva trattare un vettore riga come una colonna coricata.

## Esempi

::: example ex:cip-riesz-poly (Valutazione in 0)
Sia $V$ lo spazio dei polinomi $p(x) = a + bx$ a coefficienti complessi, con $\langle p, q \rangle = \int_0^1 \overline{p(x)}\,q(x)\,dx$. Il funzionale $\varphi(p) = p(0)$ è lineare. Il suo vettore di Riesz $u$ deve soddisfare $\langle u, 1 \rangle = \varphi(1) = 1$ e $\langle u, x \rangle = \varphi(x) = 0$. Proviamo con $u = a + bx$ a coefficienti reali. Le due condizioni sono $a + \tfrac{b}{2} = 1$ e $\tfrac{a}{2} + \tfrac{b}{3} = 0$, con soluzione $a = 4$, $b = -6$. Quindi
$$ p(0) = \int_0^1 (4 - 6x)\,p(x)\,dx $$
per ogni $p$ in $V$. Per $p = 1 + x$ l'integrale è $4 - 1 - 2 = 1 = p(0)$.
:::

In N2 la stessa idea dà il gradiente. La derivata di una funzione $f : \mathbb{R}^n \to \mathbb{R}$ in un punto è un funzionale lineare $h \mapsto Df(p)h$, e il gradiente $\nabla f(p)$ è il suo vettore di Riesz rispetto al prodotto scalare. Quindi il gradiente è perpendicolare agli insiemi di livello di $f$, come nella @fig:cip-riesz.

In dimensione infinita il teorema vale per i funzionali continui su uno spazio completo, uno spazio di Hilbert.
