---
title: "Plantilles, correspondència, macros i exportació"
sidebar_label: "S09 · Plantilles, correspondència, macros i exportació"
sidebar_position: 5
description: "Setmana 9 — Plantilles, correspondència, macros i exportació"
---

import Activitat from '@site/src/components/Activitat';

# Setmana 9 — Plantilles, correspondència, macros i exportació

**BA2 — Comunicació professional amb IA** · 3 h

## Objectius

En acabar la sessió has de ser capaç de:

1. Dissenyar una plantilla reutilitzable de document.
2. Executar una combinació de correspondència amb dades de prova.
3. Gravar una macro senzilla a LibreOffice, demanar-ne una altra a una IA en Apps Script i comparar-les.
4. Exportar un document a un altre format conservant-ne l'estructura.

## Quina eina fem servir a cada part

Aquesta sessió fa servir **dues eines, cadascuna per a una cosa**. No es fa
l'activitat dues vegades.

| Part | Què | Eina |
|---|---|---|
| 1 | Plantilla | **LibreOffice Writer** |
| 2 | Dades | **LibreOffice Calc** (la taula la genera la IA) |
| 3 | Combinació de correspondència | **LibreOffice Writer** |
| 4 | Macro, dues vegades | **LibreOffice** (gravada) i **Google Docs + Apps Script** (el codi el genera la IA) |
| 5 | Exportar | **LibreOffice Writer** |

Segueix la **guia pas a pas de LibreOffice** per a totes les parts. La part 4 és
l'única que es fa **dues vegades**, i a propòsit: primer graves una macro senzilla
a LibreOffice i després en demanes una altra a la IA en Apps Script, a Google Docs.
Una macro no viatja d'un programa a un altre, per això són dos documents de proves.

## Plantilles

Una **plantilla** és un document que serveix de motlle. Quan en crees un de nou a
partir d'ella, obtens una còpia amb l'estructura, els estils i les parts fixes ja
posades.

La pregunta no és si en saps fer una, sinó **quan val la pena**:

| Val la pena | No val la pena |
|---|---|
| El document es repeteix i sempre és igual | Cada document és diferent |
| Hi ha parts fixes (logotip, peu legal, dades de l'empresa) | Només es repeteix el format |
| El fan servir diverses persones | El fas només tu, un cop l'any |
| Importa que tots surtin iguals | No importa |

Una plantilla ben feta té **camps buits marcats visualment**. Si qui l'omple no
veu clarament què ha de canviar, acabarà enviant una carta que diu «Benvolgut
\[NOM\]».

## Combinació de correspondència

La **combinació de correspondència** (*mail merge*) genera molts documents
personalitzats a partir d'un de sol i una taula de dades.

Té tres peces:

1. **El document principal**: el text, amb camps on ha d'anar la informació
   variable.
2. **La font de dades**: una taula on cada fila és un destinatari i cada columna
   un camp.
3. **La combinació**: el procés que genera un document per fila.

L'exemple típic és una carta a 300 clients on cadascú veu el seu nom. Però
serveix per a molt més: etiquetes, certificats, factures, contractes tipus.

:::warning L'error que arruïna la feina
Els noms de les columnes han de coincidir **exactament** amb els camps. Un espai
de més, un accent diferent o una majúscula i el camp surt buit o amb un error.

I abans de generar 300 documents, **genera'n tres i mira-te'ls**. Els errors de
combinació es veuen de seguida al primer document, i molt malament quan ja has
enviat 300.
:::

## Macros

Una **macro** és una seqüència d'accions guardada per repetir-la. Hi ha tres maneres
de fer-ne, i en aquesta sessió en provarem dues.

**Gravar-la.** Poses a gravar, fas les accions, atures. El programa guarda el que
has fet. És immediat i no cal saber programar. A canvi, el que grava és fràgil:
repeteix els passos exactes, sense entendre què vols.

**Escriure-la.** Escrius directament el codi. És més net i més robust, però has de
saber-ne.

**Demanar-la a una IA.** Funciona sorprenentment bé per a coses senzilles, i és
exactament el tipus de codi on val la pena desconfiar: una macro fa canvis al
document, i si fa una cosa diferent de la que creus, els fa igualment.

A l'activitat **gravaràs** una macro senzilla a LibreOffice i després en **demanaràs**
una altra a la IA en **Apps Script**, el llenguatge de macros de Google Workspace
(és JavaScript). Amb Apps Script pots, per exemple, afegir un **menú propi** a la
barra superior de Google Docs amb una opció que executa la teva macro d'un clic.
La macro d'Apps Script has de saber explicar-la; la gravada no cal.

:::tip La regla de les macros generades
Prova-la sempre **en una còpia** del document. No en l'original. Mai.
:::

### Per a què serveixen de veritat

No per a coses espectaculars. Per a coses avorrides que fas cada dia: aplicar un
conjunt de formats, netejar un text enganxat de fora, inserir un bloc fix,
convertir unitats, treure espais dobles.

Una macro que t'estalvia trenta segons, deu vegades al dia, són vint hores l'any.

## Importar i exportar

Els documents no viuen sols: es converteixen, es comparteixen i s'obren en altres
programes.

| Format | Per a què | Què hi perds |
|---|---|---|
| **DOCX** | Intercanvi amb altres suites | Poc, si no hi ha res exòtic |
| **PDF** | Enviar a un client, imprimir | L'editabilitat. És el que vols |
| **ODT** | Format obert, LibreOffice | Poc |
| **TXT** | Només el text | Absolutament tot el format |
| **HTML** | Publicar en web | Estructura raonable, disseny no |

El que has de saber és que **cap conversió és perfecta**. El que sobreviu millor
és el que està fet amb estils; el que pitjor, el format manual, els quadres de
text i les taules complicades.

Regla: **si el document és definitiu i no s'ha d'editar més, envia'l en PDF.** T'estalvia
que arribi descol·locat i que algú el canviï sense dir-t'ho.

<Activitat num={9}>

## Activitat: La carta de renovació

:::note Enunciat en format Word
Aquesta activitat també està disponible com a document per lliurar al Moodle: <a href="../activitats/Activitat-09-plantilles-correspondencia-macros.docx">Activitat-09-plantilles-correspondencia-macros.docx</a>
:::

### Context

La Rocío Salas t'ha trobat al passadís:

> «Cada gener he d'enviar la carta de renovació del contracte de manteniment a
> tots els clients. Són quaranta cartes i les faig una per una, canviant el nom, la
> data i l'import. Hi perdo un matí sencer i sempre se me n'escapa alguna amb el
> nom de l'anterior.
>
> M'han dit que això es pot fer automàtic. Si és veritat, munta-ho.»

:::info Una sola passada
Les parts 1, 2, 3 i 5 es fan **una sola vegada, a LibreOffice**, seguint la guia
pas a pas. La part 4 es fa a Google Docs amb Apps Script. Si et trobes repetint la
plantilla o la combinació en una altra eina, para: no és el que es demana.
:::

### Part 1 — La plantilla (LibreOffice Writer)

Crea una plantilla de carta formal per a Vallcorba Informàtica amb:

- Capçalera amb les dades de l'empresa.
- Blocs per a les dades del destinatari.
- Cos amb els camps variables clarament identificats.
- Peu amb la informació legal.
- Estils reals. Cap format manual.

Desa-la com a plantilla (`.ott`).

### Part 2 — Les dades (LibreOffice Calc)

Necessites una taula amb **almenys 12 clients** de prova.

Fes-la generar per la IA. Ha de tenir, com a mínim: nom de l'empresa, persona de
contacte, adreça, tipus de contracte, import mensual i data de renovació.

Hi ha d'haver **quatre files problemàtiques** que has de crear expressament:

| Problema | Per què el poses |
|---|---|
| Un nom amb accents i una dièresi | Comprova la codificació |
| Un nom d'empresa molt llarg | Comprova que no trenca el disseny |
| Un camp buit | Comprova què passa quan falta una dada |
| Un import amb decimals | Comprova el format numèric |

### Part 3 — La combinació (LibreOffice Writer)

Executa la combinació de correspondència.

**Genera primer tres cartes i mira-te-les.** Comprova què passa amb les quatre
files problemàtiques. Anota-ho.

Després genera-les totes.

### Part 4 — La macro, dues vegades (LibreOffice + Apps Script)

Farem la mateixa tasca repetitiva amb dues macros i les compararem. Tria la tasca:
netejar espais dobles, aplicar un format al text enganxat o inserir el bloc de
signatura. **Fes sempre una còpia del document abans de provar res.**

**A. Macro gravada (LibreOffice).** Grava una macro senzilla: fes la tasca **una
sola vegada** mentre grava. No cal que en llegeixis ni n'entenguis el codi. Prova-la
a la còpia.

**B. Macro d'Apps Script (Google Docs).**

1. Crea un Google Doc de proves, enganxa-hi un text amb el mateix problema i fes-ne
   una còpia.
2. Demana a la IA un script d'**Apps Script** que faci la mateixa tasca i que
   **afegeixi un menú propi a la barra superior** amb una opció per executar-la.
   Desa el prompt que has fet servir.
3. Al Google Doc: **Extensions → Apps Script**. Enganxa-hi el codi, desa'l i
   recarrega el document. Google et demanarà autoritzar l'script la primera vegada:
   és normal.
4. Prova el menú **a la còpia**. Si no funciona o fa una cosa diferent, torna a la
   IA amb l'error exacte i anota què has canviat.
5. Explica l'script: per a cada bloc, què fa i per què hi és.

**Compara les dues:**

| | Macro gravada (LibreOffice) | Macro d'Apps Script (IA) |
|---|---|---|
| Quants passos i quant triga fer-la | | |
| Funciona a la primera? | | |
| Què fa de més o de menys | | |
| Quina faries servir i per què | | |

:::danger Prova-la en una còpia
Les macros es proven **sempre** en una còpia del document. Si fan una cosa diferent
de la que creus, no vols descobrir-ho a l'original.
:::

### Part 5 — Exportar (LibreOffice Writer)

Exporta una de les cartes combinades a PDF i a un altre format. Comprova què s'ha
mantingut i què no.

### Què has de lliurar

Un únic document de lliurament amb:

1. La plantilla (`.ott`).
2. La taula de dades amb les quatre files problemàtiques marcades.
3. Tres cartes combinades, incloent-hi almenys una de les problemàtiques.
4. Què ha passat amb cada fila problemàtica i com ho has resolt (i on: plantilla,
   dades o carta).
5. De les dues macros: una captura de la gravada; el prompt, el codi d'Apps Script,
   una captura del menú a Google Docs i l'explicació del codi; i la taula comparativa.
6. La carta exportada a PDF i a un altre format, amb una nota del que s'ha perdut
   en la conversió.

:::tip Ús de la IA
Permès per generar les dades de prova i el codi de la macro. **La macro
generada l'has de poder explicar línia per línia**: si no saps què fa una part,
treu-la o esbrina-ho.
:::

### Com s'avalua

| Nivell | Què vol dir |
|---|---|
| **Insuficient** | La combinació no funciona, o les dades de prova no tenen cap fila problemàtica |
| **Suficient** | La plantilla, la combinació i la macro funcionen |
| **Notable** | S'han detectat i resolt els problemes de les quatre files, i la comparació de les dues macros és substantiva, amb l'script d'Apps Script explicat bloc a bloc |
| **Excel·lent** | A més, la plantilla està feta perquè una altra persona la pugui fer servir sense explicacions, i s'ha identificat què es perd en cada format d'exportació i per què |

### Preguntes que et poden fer

- Què va passar amb la fila del camp buit? Com ho has resolt?
- Obre l'script d'Apps Script. Què fa aquesta línia? Què passaria si la traguessis?
- Per què vas generar tres cartes abans de generar-les totes?
- Si la Rocío ha d'afegir un client nou l'any que ve, què ha de fer?


</Activitat>

## Per saber-ne més

<!-- Pendent: enllaços i lectures opcionals. -->

## Criteris d'avaluació

| Codi | Criteri | Tractament |
|---|---|---|
| 2.2 | Dissenya plantilles. | Principal |
| 2.4 | Importa i exporta documents creats amb altres aplicacions i en altres formats. | Principal |
| 2.5 | Crea i utilitza macros en la realització de documents. | Principal |
