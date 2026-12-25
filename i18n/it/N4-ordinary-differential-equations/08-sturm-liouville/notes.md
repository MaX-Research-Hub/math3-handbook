---
title: Note
source: content/N4-ordinary-differential-equations/08-sturm-liouville/notes.md
source_hash: "af22c099"
translator: agent
reviewed_by: ""
---

## Storia

Charles Sturm lesse la sua memoria sulle equazioni lineari del secondo ordine all'Accademia delle Scienze di Parigi il 28 settembre 1833. Apparve nel 1836 nel primo volume della rivista fondata da Joseph Liouville [@sturm1836]. L'introduzione afferma che i problemi del calore e delle piccole vibrazioni conducono a queste equazioni, e che raramente si possono integrare. Quindi la memoria determina gli zeri, i cambi di segno e i massimi delle soluzioni delle equazioni direttamente dalle equazioni stesse. Sturm scrive l'equazione come $\frac{d}{dx}\big( K \frac{dV}{dx} \big) + G V = 0$, con coefficienti che dipendono da un parametro $m$. Il suo strumento principale è il rapporto $K \frac{dV}{dx} / V$, che è $\cot\theta$ per l'angolo di Prüfer della @def:strm-pruefer. Segue come varia questo rapporto quando $G$ cresce o $K$ decresce. Il teorema del numero XII, che l'@exr:strm-sturm-paper sviluppa, contiene il teorema di confronto e il conteggio degli zeri quando il parametro cresce.

Liouville presentò la sua memoria sullo sviluppo delle funzioni il 30 novembre 1835, e apparve nello stesso volume [@liouville1836]. Parte dal calore in una barra in cui calore specifico $g$, conducibilità $k$ e irraggiamento $l$ variano da punto a punto, con una condizione di tipo Robin a ciascun estremo. La separazione delle variabili porta al problema agli autovalori per le funzioni $V$, e Liouville sviluppa in queste funzioni una temperatura iniziale arbitraria. Usa i risultati di Sturm sugli zeri e sulle radici, e l'ortogonalità che segue dalla simmetria dell'@eq:strm-green. L'@exr:strm-liouville-paper legge la prima sezione. Il cambio di variabili dell'@exr:strm-liouville, che trasforma il problema in uno con $p = w = 1$, porta il nome di Liouville.

La dimostrazione di completezza nel @thm:strm-expansion risale a David Hilbert. Dal 1904 al 1910 pubblicò sei comunicazioni sulle equazioni integrali lineari [@hilbert1904]. La prima dimostra che un'equazione integrale con un nucleo simmetrico continuo ha autovalori reali e sviluppa le funzioni nelle sue autofunzioni. Le comunicazioni successive applicano questo alle funzioni di Green dei problemi al contorno, il che trasforma i problemi di Sturm e Liouville in problemi per operatori simmetrici compatti, come nella @prop:strm-green-compact.

Heinz Prüfer scrisse una soluzione in forma polare nel 1926, con $y = \rho \sin\theta$ e $p y' = \rho \cos\theta$, così che l'angolo soddisfa l'@eq:strm-pruefer del primo ordine [@pruefer1926]. Con questo angolo ricavò gli autovalori di un problema regolare, il numero di zeri delle autofunzioni e lo sviluppo delle funzioni continue in serie di autofunzioni. L'angolo è ormai lo strumento standard per la teoria delle oscillazioni e per i metodi numerici che contano gli autovalori.

Richard Courant caratterizzò gli autovalori degli operatori differenziali mediante il principio min-max @eq:strm-minmax nel 1920, e lo usò per confrontare gli autovalori di regioni e coefficienti diversi [@courant1920]. Lord Rayleigh aveva usato il quoziente @eq:strm-rayleigh con funzioni di prova per stimare l'altezza del suono dei sistemi vibranti nel suo libro sulla teoria del suono negli anni 1870.

## Dove porta questo capitolo

N7 dimostra il teorema spettrale per gli operatori autoaggiunti compatti su uno spazio di Hilbert, di cui il @thm:strm-expansion è un caso concreto. Tratta inoltre il quoziente di Rayleigh e il principio min-max in quel contesto. N8 tratta le serie di Fourier, lo sviluppo per $-y'' = \lambda y$, con la loro convergenza in ogni punto, che la teoria di questo capitolo dà solo per funzioni lisce. N9 separa le equazioni del calore, delle onde e di Laplace in regioni del piano e dello spazio. Le equazioni separate sono problemi di Sturm-Liouville, spesso singolari, come le equazioni di Bessel e di Legendre. Lì il principio di Courant confronta gli autovalori di regioni diverse, e la legge di Weyl @eq:strm-weyl diventa una legge per il numero di autovalori del laplaciano al di sotto di un valore dato. N10 usa la rotazione di un angolo, come nella trasformazione di Prüfer, per i flussi sulla circonferenza e sul toro. N23 sviluppa le funzioni speciali di Bessel, Legendre, Hermite e Laguerre come autofunzioni di problemi singolari, con i loro zeri e la loro ortogonalità. C1 tratta il calcolo numerico degli autovalori per il metodo di tiro e per le differenze finite, con le stime dell'errore che suggerisce l'esperimento dell'@exr:strm-compute.

## Altri libri

[@teschl2012, Capitolo 5] tratta i problemi di Sturm-Liouville nel contesto degli operatori simmetrici compatti. Le sezioni 5.3 e 5.4 danno i problemi regolari con le loro funzioni di Green e gli sviluppi in autofunzioni, e la sezione 5.5 la teoria delle oscillazioni con l'angolo di Prüfer. La sezione 5.6 tratta i problemi periodici, che questo capitolo tocca solo nell'@exr:strm-periodic.

Mathlib non ha la teoria di Sturm-Liouville né i teoremi sulle oscillazioni. Ha il quoziente di Rayleigh di un'applicazione lineare continua su uno spazio con prodotto scalare, `ContinuousLinearMap.rayleighQuotient`. Dimostra anche che un punto in cui questo quoziente ha un massimo o un minimo su una sfera è un autovettore, `IsSelfAdjoint.hasEigenvector_of_isMaxOn` e `IsSelfAdjoint.hasEigenvector_of_isMinOn`. Queste sono la forma astratta del ragionamento del @thm:strm-expansion. Le derivate dell'@exr:strm-lean usano `HasDerivAt.sin`, `HasDerivAt.cos` e `HasDerivAt.const_mul` [@mathlib2026].
