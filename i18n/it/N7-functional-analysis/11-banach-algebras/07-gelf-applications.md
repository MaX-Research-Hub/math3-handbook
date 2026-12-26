---
title: Applicazioni
source: content/N7-functional-analysis/11-banach-algebras/07-gelf-applications.md
source_hash: "340e2515"
translator: agent
reviewed_by: ""
---

Questa sezione applica la teoria agli operatori di moltiplicazione e all'algebra $L^1(\mathbb{R})$. L'ultima parte collega il lemma di Wiener con il teorema dei numeri primi di N5.

## Operatori di moltiplicazione

Sia $K$ uno spazio compatto di Hausdorff e sia $g \in C(K)$. Nello spazio di Banach $C(K)$, l'operatore $T_g f = g f$ ha spettro $g(K)$. Se $z \notin g(K)$, allora $1/(z - g)$ è continua e $T_{1/(z - g)}$ è l'inverso di $z - T_g$. Se $z = g(s)$, allora ogni $(z - T_g) f$ si annulla in $s$, quindi la costante $1$ non è nell'immagine di $z - T_g$.

Su $L^2[0, 1]$ vale lo stesso, e il calcolo funzionale lo spiega. Sia $M$ la moltiplicazione per $x$ su $L^2[0, 1]$ (@def:bop-multiplication). È autoaggiunto e $\sigma(M) = [0, 1]$ per la @prop:sptr-multiplication.

::: corollary cor:gelf-multiplication (Moltiplicazione per una funzione continua)
Sia $g \in C[0, 1]$ e sia $M_g f = g f$ su $L^2[0, 1]$. Allora $M_g = g(M)$ e $\sigma(M_g) = g([0, 1])$.
:::

::: proof
L'applicazione $h \mapsto M_h$ da $C[0, 1]$ a $B(L^2[0, 1])$ è lineare e moltiplicativa, con $M_1 = I$ e $M_u = M$ per $u(x) = x$. Poiché $\langle M_h f, k \rangle = \int_0^1 \overline{h f} \, k \, dx = \langle f, M_{\overline{h}} k \rangle$, si ha $M_h^* = M_{\overline{h}}$. Per la @prop:bop-mult-norm, $\lVert M_h \rVert$ è l'estremo superiore essenziale di $|h|$. Per una funzione continua $h$ questo coincide con $\max |h|$, poiché $|h| > \max |h| - \varepsilon$ su un intervallo di lunghezza positiva. Per l'unicità nel @thm:gelf-functional-calculus, $M_h = h(M)$ per ogni $h \in C[0, 1]$. Allora la @prop:gelf-spectral-mapping dà $\sigma(M_g) = g(\sigma(M)) = g([0, 1])$.
:::

::: lean cor:gelf-multiplication
:::

Questa è la parte 1 dell'@exr:sptr-multiplication-continuous, ora come conseguenza della teoria generale. Il calcolo funzionale di $M$ è la moltiplicazione: $\sqrt{M} = M_{\sqrt{x}}$, ed $e^{i t M} = M_{e^{i t x}}$ è unitario per $t$ reale, poiché $|e^{i t x}| = 1$.

## L'algebra della retta

Lo spazio di Banach $L^1(\mathbb{R})$ è un'algebra rispetto al prodotto
$$ (f * g)(x) = \int_{\mathbb{R}} f(x - y) \, g(y) \, dy . $$
Il teorema di Fubini mostra che l'integrale converge per quasi ogni $x$, che $f * g = g * f$ e che $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$. Quindi $L^1(\mathbb{R})$ è un'algebra di Banach commutativa nel senso della @def:gelf-banach-algebra, tranne che non ha unità. Ha il ruolo di $\ell^1(\mathbb{Z})$, con $\mathbb{R}$ al posto di $\mathbb{Z}$.

Per ogni $\xi \in \mathbb{R}$, la trasformata di Fourier in $\xi$,
$$ \varphi_\xi(f) = \int_{\mathbb{R}} f(x) \, e^{-i \xi x} \, dx , $$
è un'applicazione lineare non nulla con $|\varphi_\xi(f)| \le \lVert f \rVert_1$. Il teorema di Fubini e $e^{-i \xi x} = e^{-i \xi (x - y)} e^{-i \xi y}$ danno $\varphi_\xi(f * g) = \varphi_\xi(f) \, \varphi_\xi(g)$. Si può dimostrare che ogni applicazione lineare moltiplicativa non nulla su $L^1(\mathbb{R})$ è un $\varphi_\xi$. Quindi i caratteri formano una copia di $\mathbb{R}$, che è localmente compatto ma non compatto, e questo corrisponde alla mancanza dell'unità. La trasformata di Gelfand è la trasformata di Fourier.

Lo stesso vale per la circonferenza. Su $L^1(\mathbb{T})$, con il prodotto $(f * g)(t) = \frac{1}{2 \pi} \int_0^{2 \pi} f(t - s) g(s) \, ds$, i caratteri sono i coefficienti di Fourier $f \mapsto c_n(f)$ con $n \in \mathbb{Z}$. Quindi i caratteri del gruppo $\mathbb{Z}$ formano $\mathbb{T}$, quelli di $\mathbb{T}$ formano $\mathbb{Z}$ e quelli di $\mathbb{R}$ formano $\mathbb{R}$. Questo è l'inizio della dualità di Pontryagin di N8, per tutti i gruppi abeliani localmente compatti.

## Collegamento: il teorema tauberiano di Wiener {#sec:gelf-tauberian link=N5}

Questa parte usa N5 e il resto del libro non ne dipende.

Un teorema tauberiano passa dal limite di una media di una funzione al limite di altre medie. La versione di Wiener per $L^1(\mathbb{R})$ è la seguente [@wiener1932]. Sia $k \in L^1(\mathbb{R})$ con $\varphi_\xi(k) \ne 0$ per ogni $\xi \in \mathbb{R}$.

1. Le traslazioni $x \mapsto k(x - y)$ con $y \in \mathbb{R}$ generano un sottospazio denso di $L^1(\mathbb{R})$.
2. Sia $h$ limitata e misurabile su $\mathbb{R}$, e supponi che $(k * h)(x) \to c \, \varphi_0(k)$ per $x \to \infty$. Allora $(g * h)(x) \to c \, \varphi_0(g)$ per ogni $g \in L^1(\mathbb{R})$.

Un sottospazio chiuso di $L^1(\mathbb{R})$ che contiene tutte le traslazioni dei suoi elementi è un ideale chiuso, e viceversa. Quindi la parte 1 dice che $k$ non appartiene a nessun ideale chiuso proprio. L'ipotesi dice che nessun carattere si annulla in $k$, come nel @thm:gelf-wiener. Poiché $L^1(\mathbb{R})$ non ha unità, per la dimostrazione serve anche una forma locale del lemma di Wiener, che non diamo qui.

La parte 2 segue dalla parte 1. Sia $E$ l'insieme dei $g \in L^1(\mathbb{R})$ tali che $(g * h)(x) \to c \, \varphi_0(g)$. È un sottospazio e contiene tutte le traslazioni dei suoi elementi. È chiuso, poiché $|(g * h)(x)| \le \lVert g \rVert_1 \lVert h \rVert_\infty$ e $|\varphi_0(g)| \le \lVert g \rVert_1$. Contiene $k$, quindi $E = L^1(\mathbb{R})$ per la parte 1.

Wiener usò questo teorema per dimostrare il @thm:gz-prime-number. Sia $\psi(x) = \sum_{p^m \le x} \ln p$, la somma sulle potenze dei primi. Il teorema dei numeri primi segue da $\psi(x) / x \to 1$. Per $\operatorname{Re} s > 1$ il prodotto di Eulero e una sommazione per parti danno
$$ - \frac{\zeta'(s)}{\zeta(s)} = \sum_{p, m} \frac{\ln p}{p^{m s}} = s \int_1^\infty \psi(x) \, x^{-s - 1} \, dx . $$
Wiener applicò la parte 2 a $h(u) = e^{-u} \psi(e^u)$, con un nucleo $k$ costruito a partire da $\zeta$. La condizione $\varphi_\xi(k) \ne 0$ diventa allora la condizione $\zeta(1 + i t) \ne 0$ per $t$ reale, $t \ne 0$, che è il @thm:gz-no-zeros-line. La @fig:gelf-tauberian confronta $|\zeta|$ sulla retta $\operatorname{Re} s = 1$ con $|\zeta|$ sulla retta critica.

::: figure fig:gelf-tauberian {fig=n7-gelf-tauberian width=0.95}
Il modulo $|\zeta(1 + i t)|$ per $2 \le t \le 30$, e $|\zeta(\frac12 + i t)|$ in grigio sullo stesso intervallo, calcolato con la sommazione di Eulero-Maclaurin.
:::

Sulla retta $\operatorname{Re} s = 1$ il modulo resta maggiore di $0.3$ in questo intervallo, mentre sulla retta critica arriva a $0$ in $t \approx 14.1347$, $21.0220$ e $25.0109$. La condizione del @thm:gelf-wiener, che una funzione non abbia zeri su una retta, è la condizione di cui Wiener aveva bisogno per i numeri primi.

::: check chk:gelf-applications
1. Trova lo spettro di $T_g$ su $C[0, 1]$ per $g(s) = s (1 - s)$.
2. Sia $g(x) = e^{i \pi x}$ su $[0, 1]$. Dimostra che $M_g$ è unitario e trova $\sigma(M_g)$.
3. Sia $f$ l'indicatrice di $[0, 1]$. Calcola $f * f$ e verifica che $\varphi_\xi(f * f) = \varphi_\xi(f)^2$ per $\xi \ne 0$.
:::
