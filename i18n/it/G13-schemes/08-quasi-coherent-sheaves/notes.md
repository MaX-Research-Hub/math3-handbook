---
title: Note
source: content/G13-schemes/08-quasi-coherent-sheaves/notes.md
source_hash: "109749d9"
translator: agent
reviewed_by: ""
---

## Storia

La coerenza nasce dalle funzioni di più variabili complesse. Oka [@oka1950] e Cartan [@cartan1950] studiarono gli ideali e i moduli di funzioni olomorfe, e il passaggio dalle relazioni locali alle relazioni vicino a ogni punto. Cartan dice che Oka scrisse il suo articolo nel 1948 senza conoscere l'articolo di Cartan del 1944. Cartan lesse il manoscritto di Oka e diede una dimostrazione più semplice del suo teorema, poi un secondo teorema. Noi non dimostriamo i loro teoremi. Serre portò i fasci coerenti sulle varietà algebriche con la topologia di Zariski [@serre1955]. Su una varietà affine essi sono i moduli finitamente generati sull'anello delle coordinate (n. 49, Teorema 1). Il suo Teorema 1 nel n. 55 è l'origine del @thm:qcoh-serre, e il n. 60 contiene i moduli graduati. Grothendieck usò i fasci di moduli su uno spazio qualsiasi dotato di un fascio di anelli come categoria abeliana [@grothendieck1957]. Nello spettro di un anello qualsiasi il @thm:qcoh-affine è il Teorema 1.4.1 degli Éléments [@grothendieck1960]. Nella Sezione 9.4 di quest'opera si trova l'estensione dei fasci quasicoerenti. Una dimostrazione elementare del teorema nell'@exr:qcoh-line-bundles-sum è dovuta a Hazewinkel e Martin [@hazewinkelmartin1982].

## Dove porta

Il Capitolo 9 studia i fasci localmente liberi di rango $1$ e le applicazioni nello spazio proiettivo che essi determinano. Il Capitolo 10 fa delle differenziali un fascio quasicoerente, e il Capitolo 11 si chiede quando un fascio è piatto sulla base. L'A10 contiene la coomologia dei fasci, che misura ciò che si perde dalle sezioni globali.

In Mathlib [@mathlib2026] il fascio di un modulo è `AlgebraicGeometry.tilde`, e `tilde.adjunction` è la sua aggiunzione con le sezioni globali. La classe `SheafOfModules.IsQuasicoherent` è la @def:qcoh-quasi-coherent, e `isQuasicoherent_iff_isIso_fromTildeΓ` fa parte del @thm:qcoh-affine. Gli ideali del @thm:qcoh-closed si trovano in `AlgebraicGeometry.Scheme.IdealSheafData`, come un ideale per ogni aperto affine. Non abbiamo trovato lì né il @thm:qcoh-constant-rank né il @thm:qcoh-serre.

## Altri libri

Hartshorne presenta i risultati principali nel Capitolo II, Sezione 5, con molti risultati locali come esercizi [@hartshorne1977]. Görtz e Wedhorn trattano i fasci quasicoerenti nel Capitolo 7, gli spettri relativi nel Capitolo 11 e gli schemi proiettivi nel Capitolo 13 [@gortzwedhorn2010]. Vakil definisce i fasci quasicoerenti con i moduli sugli aperti affini e fornisce molti esempi [@vakil2025]. Il Stacks project contiene gli enunciati generali per gli spazi puntati da un anello [@stacksproject2026].
