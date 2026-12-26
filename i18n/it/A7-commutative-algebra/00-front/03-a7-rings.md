---
title: Gli anelli di questo libro
source: content/A7-commutative-algebra/00-front/03-a7-rings.md
source_hash: "63beee4b"
translator: agent
reviewed_by: ""
---

Gli anelli di questa pagina attraversano tutto il libro. Ogni capitolo li incontra prima di enunciare un teorema, e ogni teorema viene verificato su di essi. Questa pagina dà ogni anello con un'immagine del suo spettro, la sua dimensione e i capitoli che lo usano. Quando un anello ha pochi elementi invertibili, nilpotenti o idempotenti, la pagina li elenca. La @fig:a7-spectra disegna gli spettri degli anelli dei numeri, e la @fig:a7-curves disegna i punti reali degli anelli delle curve e delle superfici. Il pacchetto Go `examples/A7/rings` verifica i numeri di questa pagina: gli elementi invertibili, i nilpotenti e gli idempotenti di $\mathbb{Z}/n$, le fibre degli anelli quadratici, le funzioni di Hilbert, le lunghezze e le radici $p$-adiche.

::: figure fig:a7-spectra (Gli spettri degli anelli dei numeri) {fig=a7-front-spectra width=0.95}
Gli spettri degli anelli dei numeri. Ogni punto è un ideale massimale, e l'etichetta $(0)$ indica il punto generico di un dominio. Riga superiore: $\operatorname{Spec} \mathbb{Z}$, poi $\operatorname{Spec} \mathbb{Z}/12$ con i suoi due punti, e l'applicazione $\operatorname{Spec} \mathbb{Z}[i] \to \operatorname{Spec} \mathbb{Z}$ con le sue fibre sopra 2, 3 e 5. Un cerchietto attorno a un punto indica un punto che conta due volte: l'anello locale di $\mathbb{Z}/12$ in $(2)$ è $\mathbb{Z}/4$, e $(2) = (1 + i)^2$ in $\mathbb{Z}[i]$. Riga inferiore: $\operatorname{Spec} \mathbb{Z}[x]$ come lo disegnò Mumford, con le fibre sopra 2, 3, 5 e 7, la fibra generica sopra $(0)$ tratteggiata, e la retta $V(x)$. Infine gli spettri di $\mathbb{Z}_{(p)}$, $\mathbb{Z}_p$ e $k[[x]]$, ciascuno con un punto chiuso e un punto generico.
:::

::: figure fig:a7-curves (I punti reali di sei anelli di curve e superfici) {fig=a7-front-curves width=0.95}
I punti reali di sei anelli di curve e superfici. (a) Il nodo $y^2 = x^3 + x^2$, che si interseca in se stesso nell'origine. (b) La cuspide $y^2 = x^3$. (c) I due assi $xy = 0$. (d) L'ideale $(x^2, xy)$: i suoi zeri sono l'asse $y$, e il cerchietto indica il punto immerso nell'origine. (e) Il cono $xz = y^2$, un cono doppio con vertice nell'origine. (f) La cubica gobba $(t, t^2, t^3)$ nello spazio, con la sua ombra, la parabola $y = x^2$, tratteggiata nel piano $z = 0$.
:::

## Gli interi $\mathbb{Z}$

I primi di $\mathbb{Z}$ sono $(0)$ e gli ideali $(p)$ con $p$ un numero primo. Gli ideali $(p)$ sono i punti chiusi, e $(0)$ è il punto generico: la sua chiusura è tutto lo spettro. Le catene più lunghe di primi sono $(0) \subset (p)$, quindi $\dim \mathbb{Z} = 1$. Gli elementi invertibili sono $\pm 1$, l'unico nilpotente è 0, e i soli idempotenti sono 0 e 1. Ogni capitolo usa $\mathbb{Z}$.

## Gli anelli $\mathbb{Z}/n$ e $\mathbb{Z}/12$

I primi di $\mathbb{Z}/n$ sono gli ideali $(p)$ con $p$ primo che divide $n$, e ciascuno di essi è massimale, quindi $\dim \mathbb{Z}/n = 0$. Se $n$ ha $r$ fattori primi distinti, allora $\mathbb{Z}/n$ ha $2^r$ idempotenti. I nilpotenti sono i multipli del prodotto di questi primi, quindi ce ne sono $n/\operatorname{rad}(n)$. Qui $\operatorname{rad}(n)$ è il prodotto dei primi distinti che dividono $n$.

$\mathbb{Z}/12$ è il primo anello con nilpotenti e idempotenti diversi da 0 e 1. I suoi sei ideali sono $(d)$ per $d = 1, 2, 3, 4, 6, 12$, e i suoi due primi sono $(2)$ e $(3)$. Gli elementi invertibili sono 1, 5, 7 e 11, i nilpotenti sono 0 e 6, e gli idempotenti sono 0, 1, 4 e 9. L'idempotente 9 è 1 modulo 4 e 0 modulo 3, e spezza $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$. Il punto $(2)$ conta due volte, poiché il suo anello locale $\mathbb{Z}/4$ ha il nilpotente 2. I capitoli da 1 a 4 usano questi anelli, e il Capitolo 3 spezza ogni anello artiniano nello stesso modo.

## L'anello dei polinomi $\mathbb{Z}[x]$

$\mathbb{Z}[x]$ ha dimensione 2, con la catena $(0) \subset (p) \subset (p, x)$. I suoi primi sono di tre tipi. Il primo è $(0)$. Il secondo è un ideale principale $(p)$ con $p$ primo, oppure $(f)$ con $f$ irriducibile di grado positivo. Il terzo è un ideale massimale $(p, f)$, dove $f$ è monico e irriducibile modulo $p$. I primi che contengono $p$ formano la fibra sopra $p$, una copia di $\operatorname{Spec} \mathbb{F}_p[x]$. I primi che intersecano $\mathbb{Z}$ solo in 0 formano la fibra generica, una copia di $\operatorname{Spec} \mathbb{Q}[x]$. Gli elementi invertibili sono $\pm 1$. I capitoli 1, 6 e 7 usano $\mathbb{Z}[x]$.

## Il piano $k[x, y]$, il nodo, la cuspide e i due assi

Sia $k$ un campo algebricamente chiuso di caratteristica 0. $k[x, y]$ ha dimensione 2, e i suoi elementi invertibili sono le costanti non nulle. I suoi ideali massimali sono gli ideali $(x - a, y - b)$, uno per ogni punto del piano. I suoi altri primi sono $(0)$ e gli ideali $(f)$ con $f$ irriducibile.

Il nodo è $A = k[x, y]/(y^2 - x^3 - x^2)$. È un dominio di dimensione 1. Nell'origine i termini di grado più basso dell'equazione sono $y^2 - x^2 = (y - x)(y + x)$, quindi lì la curva ha due rette tangenti. La cuspide è $A = k[x, y]/(y^2 - x^3)$, un dominio di dimensione 1. L'applicazione $x \mapsto t^2$, $y \mapsto t^3$ la identifica con l'anello $k[t^2, t^3]$, e la sua chiusura integrale è $k[t]$. Per il nodo e per la cuspide, con $\mathfrak{m} = (x, y)$, la lunghezza di $A/\mathfrak{m}^n$ è $2n - 1$. Il Capitolo 9 ricava da questo che la molteplicità nell'origine è 2. I due assi sono $A = k[x, y]/(xy)$, un anello di dimensione 1 che non è un dominio. I suoi primi minimali sono $(x)$ e $(y)$, e le sue due componenti si incontrano nell'origine. La lunghezza di $A/\mathfrak{m}^n$ è di nuovo $2n - 1$.

Il nodo compare nei capitoli 9, 11 e 13, e la cuspide nei capitoli 5, 6, 9, 11 e 13. I due assi compaiono nei capitoli 1, 2, 4, 9 e 12.

## Il cono $xz = y^2$

Il cono è $A = k[x, y, z]/(xz - y^2)$, un dominio di dimensione 2. L'applicazione $x \mapsto s^2$, $y \mapsto st$, $z \mapsto t^2$ lo identifica con l'anello $k[s^2, st, t^2]$. Le forme di grado $n$ in $A$ hanno base $s^{2n}, s^{2n - 1}t, \dots, t^{2n}$, quindi la funzione di Hilbert è $2n + 1$. Il primo $(x, y)$ è l'ideale di una retta sul cono. Ha altezza 1, e non è principale. Al vertice $\mathfrak{m}/\mathfrak{m}^2$ ha dimensione 3, più della dimensione 2 del cono, quindi il vertice è singolare. Il gradiente $(z, -2y, x)$ di $xz - y^2$ si annulla solo nel vertice, quindi ogni altro punto è liscio. I capitoli 4, 9 e 11 usano il cono.

## La cubica gobba

La cubica gobba è la curva $(t, t^2, t^3)$ nello spazio. Il suo ideale in $k[x, y, z]$ è $(y - x^2, z - x^3)$, e il suo anello è $k[t]$, di dimensione 1. La sua chiusura nello spazio proiettivo è l'insieme dei punti $(w : x : y : z) = (s^3 : s^2t : st^2 : t^3)$, e la curva nello spazio è la parte dove $w = 1$. L'ideale omogeneo di questa chiusura in $k[w, x, y, z]$ è generato dai minori $2 \times 2$ di
$$\begin{pmatrix} w & x & y \\ x & y & z \end{pmatrix},$$
cioè $wy - x^2$, $wz - xy$ e $xz - y^2$. L'anello quoziente è $k[s^3, s^2t, st^2, t^3]$, e le sue forme di grado $n$ sono le forme di grado $3n$ in $s$ e $t$. Quindi la sua funzione di Hilbert è $3n + 1$. L'ideale omogeneo ha altezza 2, e il Capitolo 7 dimostra che due qualsiasi dei suoi elementi non lo generano. I capitoli 7, 9, 11 e 13 usano la cubica gobba.

## L'anello $k[x, y]/(x^2, xy)$

Sia $A = k[x, y]/(x^2, xy)$. Il suo nilradicale è $(x)$, e qui $(x)$ è la retta $kx$, poiché $x^2 = xy = 0$. Quindi $\operatorname{Spec} A$ è l'asse $y$, e $\dim A = 1$. L'ideale ha la decomposizione primaria $(x^2, xy) = (x) \cap (x^2, y)$. Il primo $(x)$ è minimale e $(x, y)$ è immerso, quindi l'origine è un punto immerso sull'asse $y$. Gli elementi invertibili sono $c + \lambda x$ con $c \neq 0$, i nilpotenti sono $\lambda x$, e gli idempotenti sono 0 e 1. La funzione di Hilbert è $1, 2, 1, 1, 1, \dots$: in grado 1 le forme $x$ e $y$, e in ogni grado superiore solo $y^n$. I capitoli 1, 2, 3, 4 e 9 usano questo anello.

## I interi di Gauss $\mathbb{Z}[i]$

$\mathbb{Z}[i]$ è un dominio a ideali principali di dimensione 1, e i suoi elementi invertibili sono $\pm 1$ e $\pm i$. La fibra di $\operatorname{Spec} \mathbb{Z}[i] \to \operatorname{Spec} \mathbb{Z}$ sopra $p$ si legge dalle radici di $x^2 + 1$ modulo $p$. Sopra 2 c'è un punto $(1 + i)$, e $(2) = (1 + i)^2$. Sopra un primo $p \equiv 3 \pmod 4$ c'è un punto $(p)$. Sopra un primo $p \equiv 1 \pmod 4$ ci sono due punti, come $(2 + i)$ e $(2 - i)$ sopra 5. I capitoli 2, 5 e 10 usano $\mathbb{Z}[i]$.

## L'anello $\mathbb{Z}[\sqrt{-5}]$

$\mathbb{Z}[\sqrt{-5}]$ è un dominio di Dedekind di dimensione 1, e i suoi elementi invertibili sono $\pm 1$. La norma $a^2 + 5b^2$ non vale mai 2 né 3, quindi $2$, $3$ e $1 \pm \sqrt{-5}$ sono irriducibili, e $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ ha due scomposizioni. Gli ideali si scompongono in un solo modo: $(2) = (2, 1 + \sqrt{-5})^2$ e $(3) = (3, 1 + \sqrt{-5})(3, 1 - \sqrt{-5})$. Sopra 5 c'è un punto $(\sqrt{-5})$, e sopra 7 ce ne sono due. L'ideale $(2, 1 + \sqrt{-5})$ non è principale, e il gruppo delle classi è $\mathbb{Z}/2$. I capitoli 2, 5 e 10 usano questo anello.

## L'anello $\mathbb{Z}[(1 + \sqrt{-3})/2]$

Sia $\omega = (1 + \sqrt{-3})/2$, una radice di $x^2 - x + 1$. L'anello $\mathbb{Z}[\omega]$ è la chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(\sqrt{-3})$, ed è più grande di $\mathbb{Z}[\sqrt{-3}]$. È un dominio a ideali principali di dimensione 1. I suoi elementi invertibili sono le sei potenze di $\omega$, le radici seste dell'unità. Il primo 2 resta primo, $(3) = (\sqrt{-3})^2$, e $7 = (2 + \omega)(3 - \omega)$ si spezza in due punti. Il Capitolo 5 si apre con questo anello.

## Gli anelli locali $\mathbb{Z}_{(p)}$, $\mathbb{Z}_p$ e $k[[x]]$

$\mathbb{Z}_{(p)}$ è l'anello delle frazioni $a/b$ con $p \nmid b$. È un anello di valutazione discreta di dimensione 1, con due primi, $(0)$ e $(p)$. I suoi elementi invertibili sono le frazioni $a/b$ con $p \nmid a$ e $p \nmid b$. I capitoli 2, 10 e 11 lo usano.

L'anello $\mathbb{Z}_p$ degli interi $p$-adici è il completamento di $\mathbb{Z}_{(p)}$. È di nuovo un anello di valutazione discreta con i due primi $(0)$ e $(p)$, e i suoi elementi invertibili sono gli interi $p$-adici non divisibili per $p$. Modulo $5$, $5^2$, $5^3$, $5^4$, $5^5$ e $5^6$, l'equazione $x^2 = -1$ ha le soluzioni 2, 7, 57, 182, 2057 e 14557, e ciascuna solleva quella precedente. Il metodo di Hensel della Sezione 8.8 continua la catena, quindi $-1$ è un quadrato in $\mathbb{Z}_5$. Il Capitolo 8 usa $\mathbb{Z}_p$.

L'anello $k[[x]]$ delle serie formali sopra un campo è un anello di valutazione discreta con i due primi $(0)$ e $(x)$. Una serie è invertibile esattamente quando il suo termine noto non è 0. Per esempio, $1/(1 - x - x^2) = 1 + x + 2x^2 + 3x^3 + 5x^4 + 8x^5 + \cdots$ ha i numeri di Fibonacci come coefficienti. I capitoli 8, 10 e 11 usano $k[[x]]$.
