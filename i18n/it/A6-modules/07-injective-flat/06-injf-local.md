---
title: Proprietà locali
source: content/A6-modules/07-injective-flat/06-injf-local.md
source_hash: "c048b419"
translator: agent
reviewed_by: ""
---

## Un primo alla volta

Un gruppo abeliano finito $A$ è la somma diretta delle sue localizzazioni $A_{(p)}$, quindi $A = 0$ esattamente quando ogni $A_{(p)}$ è $0$. Per $A = \mathbb{Z}/60$ le localizzazioni in $2$, $3$ e $5$ sono $\mathbb{Z}/4$, $\mathbb{Z}/3$ e $\mathbb{Z}/5$, e $0$ negli altri primi. Per $\mathbb{Q}/\mathbb{Z}$, la localizzazione in $p$ è $\mathbb{Z}(p^\infty)$ (@exr:injf-local-groups). La @fig:injf-local mostra entrambi i casi.

Le applicazioni si possono verificare nello stesso modo. Sia $f: \mathbb{Z} \to \mathbb{Z}$ l'applicazione $x \mapsto 2x$. In un primo $p \neq 2$, $f_{(p)}$ è la moltiplicazione per $2$ su $\mathbb{Z}_{(p)}$, ed è biiettiva, poiché lì $2$ è invertibile. In $p = 2$, $f_{(2)}$ è iniettiva ma non suriettiva, poiché $1 \notin 2\mathbb{Z}_{(2)}$. Quindi $f$ è iniettiva e non suriettiva, e il primo che lo rivela è $2$.

::: figure fig:injf-local {fig=a6-injf-local width=0.95}
Due gruppi abeliani visti un primo alla volta. I primi $2, 3, 5, 7, 11$ sono segnati su una retta. Sopra ogni primo c'è la localizzazione di $\mathbb{Z}/60$ in quel primo: $\mathbb{Z}/4$, $\mathbb{Z}/3$, $\mathbb{Z}/5$, e $0$ in $7$ e $11$. Sotto ogni primo c'è la localizzazione di $\mathbb{Q}/\mathbb{Z}$, il gruppo di Prüfer $\mathbb{Z}(p^\infty)$.
:::

Per un ideale massimale $\mathfrak{m}$ e un'applicazione $f: M \to N$, scriviamo $f_{\mathfrak{m}}: M_{\mathfrak{m}} \to N_{\mathfrak{m}}$ per $(R \setminus \mathfrak{m})^{-1} f$, cioè $f_{\mathfrak{m}}(x/s) = f(x)/s$.

::: theorem thm:injf-local-global (Dal locale al globale)
Sia $R$ un anello commutativo e $M$ un $R$-modulo.

1. Se $M_{\mathfrak{m}} = 0$ per ogni ideale massimale $\mathfrak{m}$ di $R$, allora $M = 0$.
2. Un'applicazione lineare $f: M \to N$ è iniettiva esattamente quando $f_{\mathfrak{m}}$ è iniettiva per ogni ideale massimale $\mathfrak{m}$. È suriettiva esattamente quando $f_{\mathfrak{m}}$ è suriettiva per ogni $\mathfrak{m}$.
:::

::: proof
1. Sia $x \in M$ con $x \neq 0$. L'insieme $I = \{r \in R : rx = 0\}$ è un ideale, e $1 \notin I$. Per la @prop:rquo-maximal-exists, $I$ è contenuto in un ideale massimale $\mathfrak{m}$. Se $x/1 = 0$ in $M_{\mathfrak{m}}$, allora $ux = 0$ per un certo $u \notin \mathfrak{m}$. Ma allora $u \in I \subseteq \mathfrak{m}$, il che è impossibile. Quindi $x/1 \neq 0$, e $M_{\mathfrak{m}} \neq 0$.

2. Sia $K = \ker f$. La successione $0 \to K \to M \xrightarrow{f} N$ è esatta, quindi per la @prop:injf-localization-exact, $0 \to K_{\mathfrak{m}} \to M_{\mathfrak{m}} \to N_{\mathfrak{m}}$ è esatta, e $\ker f_{\mathfrak{m}} \cong K_{\mathfrak{m}}$. Se $f$ è iniettiva, allora $K = 0$ e ogni $K_{\mathfrak{m}} = 0$. Se ogni $f_{\mathfrak{m}}$ è iniettiva, allora ogni $K_{\mathfrak{m}} = 0$, e $K = 0$ per il punto 1. Per le applicazioni suriettive, sia $C = N/f(M)$. La successione esatta $M \to N \to C \to 0$ dà la successione esatta $M_{\mathfrak{m}} \to N_{\mathfrak{m}} \to C_{\mathfrak{m}} \to 0$, quindi $f_{\mathfrak{m}}$ è suriettiva esattamente quando $C_{\mathfrak{m}} = 0$. Il punto 1 conclude la dimostrazione come prima.
:::

::: lean thm:injf-local-global
:::

Gli ideali massimali di $\mathbb{Z}$ sono gli ideali $p\mathbb{Z}$. Quindi un gruppo abeliano è $0$ quando ogni $A_{(p)}$ è $0$, e un omomorfismo di gruppi abeliani è iniettivo o suriettivo quando lo è in ogni primo. Un solo primo non basta: $\mathbb{Z}/3$ ha $(\mathbb{Z}/3)_{(2)} = 0$.

Una proprietà dei moduli o delle applicazioni è locale quando equivale alla stessa proprietà in ogni ideale massimale. Il teorema dice che essere $0$, per un modulo, ed essere iniettiva o suriettiva, per un'applicazione, sono proprietà locali. Anche la piattezza è locale, e l'@exr:injf-flat-local lo dimostra per i gruppi abeliani. L'anello $R_{\mathfrak{m}}$ ha un solo ideale massimale, come $\mathbb{Z}_{(p)}$ (@prop:idom-local). I suoi elementi non invertibili sono le frazioni $a/s$ con $a \in \mathfrak{m}$, e formano un ideale. Il Capitolo 9 chiama locali questi anelli e studia i moduli su di essi. Una proprietà locale si può verificare sugli anelli locali, dove i moduli sono più facili da gestire.

::: check chk:injf-local
1. Per $f: \mathbb{Z}/12 \to \mathbb{Z}/12$, $x \mapsto 2x$, trova i primi $p$ per cui $f_{(p)}$ non è iniettiva.
2. Sia $M = \bigoplus_p \mathbb{Z}/p$, la somma su tutti i primi. Trova $M_{(q)}$ per un primo $q$.
3. Dimostra che $x \mapsto 6x$ su $\mathbb{Z}$ non è suriettiva, trovando i primi per cui la sua localizzazione non è suriettiva.
:::
