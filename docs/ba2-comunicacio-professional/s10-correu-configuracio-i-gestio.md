---
title: "Correu electrònic: configuració i gestió"
sidebar_label: "S10 · Correu electrònic: configuració i gestió"
sidebar_position: 6
description: "Setmana 10 — Correu electrònic: configuració i gestió"
---

import Activitat from '@site/src/components/Activitat';

# Setmana 10 — Correu electrònic: configuració i gestió

**BA2 — Comunicació professional amb IA** · 3 h

## Objectius

En acabar la sessió has de ser capaç de:

1. Configurar un compte de correu en un client d'escriptori i identificar els
   elements d'un missatge.
2. Construir un sistema d'etiquetes i filtres que respongui a una necessitat
   concreta, i demostrar que funciona.
3. Operar amb la llibreta d'adreces i l'agenda electrònica.

## Què és de veritat un correu

Un correu no és el que veus. El que veus és el cos; a sota hi ha una capçalera
amb molta més informació.

| Element | Què és |
|---|---|
| **De** (*From*) | Qui diu que l'envia. **Es pot falsificar** |
| **Per a** (*To*) | Destinataris principals |
| **Còpia** (*Cc*) | Destinataris en còpia. Tothom es veu |
| **Còpia oculta** (*Cco/Bcc*) | Destinataris ocults. Ningú no sap qui hi és |
| **Assumpte** | La línia que decideix si l'obren |
| **Respon a** (*Reply-To*) | On van les respostes, si no és el remitent |
| **Data** | Quan es va enviar |
| **Received** | El recorregut real del missatge, servidor a servidor |
| **Authentication-Results** | Si el servidor ha pogut comprovar que el remitent és qui diu (SPF, DKIM, DMARC) |
| **Message-ID** | Identificador únic |
| **Adjunts** | Fitxers codificats dins del missatge |

Les capçaleres completes es poden veure sempre (a Gmail, «Mostra l'original»; a
Thunderbird, **Ctrl+U**). Són el primer lloc on es mira quan se sospita d'un
correu fraudulent: el camp *De* pot dir el que vulgui, però el recorregut dels
servidors és molt més difícil de falsificar.

### Com es llegeix una capçalera

- **Les línies `Received` es llegeixen de baix a dalt.** Cada servidor n'afegeix
  una a dalt de tot quan el missatge li passa per les mans: la de baix és el
  primer servidor i la de dalt, l'últim.
- **El temps de viatge** és la diferència entre l'hora de la línia de baix i la de
  dalt. Si hi ha un salt gran entre dos servidors, el missatge ha esperat en algun lloc (una cua, una comprovació antispam…).
- **L'adjunt** surt com una part més del missatge (`Content-Disposition:
  attachment`), codificada en text (base64). El correu és un fitxer de text i els
  adjunts hi van dins.
- **Les línies `X-…`** són afegits d'algun programa pel camí, no del remitent.

La línia `Authentication-Results` és la que decideix si un correu acaba a brossa.
Té tres comprovacions:

| Comprovació | Què mira | Si falla |
|---|---|---|
| **SPF** | Que el servidor que ha enviat el correu està a la llista que el domini del remitent ha declarat | Qui ho envia no n'és el servidor oficial |
| **DKIM** | Que el missatge porta la signatura del domini i no s'ha modificat pel camí | El missatge s'ha tocat, o no el signa qui diu |
| **DMARC** | Que el domini que surt a *De* coincideix amb el que ha passat SPF o DKIM, i què fer si no | El *De* no és de fiar |

`pass` vol dir que ha passat; `fail`, que ha fallat; `none`, que no hi havia res a
comprovar. Un correu que diu «Gestoria Amat» al *De* però falla SPF i DMARC no ve
de la gestoria.

:::tip Cco no és una cortesia, és protecció de dades
Si envies un correu a quaranta clients posant-los tots a *Per a*, acabes de
comunicar l'adreça de cadascun a tots els altres. Això és una cessió de dades
personals sense base jurídica.

Per a enviaments múltiples: **Cco sempre**, o combinació de correspondència.
:::

## Els protocols

Quan envies un correu, no viatja directament de tu al destinatari.

| Protocol | Per a què | Port habitual |
|---|---|---|
| **SMTP** | **Enviar** | 587 amb xifratge |
| **IMAP** | **Llegir** deixant els missatges al servidor | 993 |
| **POP3** | **Descarregar** i (normalment) esborrar del servidor | 995 |

La diferència entre IMAP i POP3 és la que fa tenir sentit tota la resta:

- **IMAP**: els missatges viuen al servidor. Els veus igual des del mòbil, el
  portàtil i el web. Si esborres al mòbil, s'esborra a tot arreu.
- **POP3**: els missatges es descarreguen a un dispositiu. Si els descarrega el
  portàtil, al mòbil ja no hi són.

**Per a un ús professional, IMAP sempre.** POP3 només té sentit en casos molt
concrets, com un servidor amb molt poc espai.

### Configurar un compte

Per configurar un compte en un client com Thunderbird necessites:

- Adreça i contrasenya.
- Servidor d'entrada (IMAP), port i tipus de xifratge.
- Servidor de sortida (SMTP), port i tipus de xifratge.
- Si cal autenticació per enviar (gairebé sempre sí).

La majoria de clients ho detecten sols per als proveïdors coneguts. Quan no ho
fan, és quan cal saber què hi va, i és exactament la situació que et trobaràs en
un client amb un domini propi.

:::warning Contrasenyes d'aplicació
Molts proveïdors ja no accepten la contrasenya normal des d'un client de correu.
Cal generar una **contrasenya d'aplicació** específica, o configurar OAuth.

Amb **OAuth** (el que fa servir el compte del centre) no escrius la contrasenya a
Thunderbird: l'escrius a la pàgina del proveïdor, que et mostra què podrà fer el
programa amb el teu compte. **Llegeix aquests permisos abans d'acceptar.**

Si un compte «no deixa entrar» des de Thunderbird però funciona al web, és
gairebé sempre això.
:::

## Organitzar la bústia

Una bústia amb 4.000 missatges sense llegir no és un problema de volum: és un
problema de sistema.

**Etiquetes o carpetes.** Una carpeta és un lloc: un missatge hi és o no hi és.
Una etiqueta és una marca: un missatge en pot tenir diverses. Gmail treballa amb
etiquetes encara que sembli que són carpetes.

**Filtres.** Regles que s'apliquen soles quan arriba un missatge: etiquetar,
moure a una carpeta, marcar com a important, reenviar, esborrar. Un bon joc de
filtres fa que la bústia s'ordeni sola.

**Cerca.** Amb operadors (`from:`, `subject:`, `has:attachment`, `before:`), la
cerca sol ser més ràpida que qualsevol estructura de carpetes.

### Com dissenyar el sistema

L'error habitual és fer una carpeta per cada cosa. Al cap de dos mesos hi ha
seixanta carpetes i ningú no sap on desar res.

Un sistema que funciona respon a **què has de fer amb el missatge**, no a de què
tracta:

| Etiqueta | Significat |
|---|---|
| **Acció** | He de fer alguna cosa jo |
| **Esperant** | He respost i espero resposta |
| **Referència** | No he de fer res, però ho voldré trobar |
| Per client | Transversal a les anteriors |

Tres o quatre etiquetes d'estat, més una per client, cobreixen gairebé tot.

La màquina pot fer el que és mecànic (de qui és el missatge) i tu el que demana
criteri (què cal fer-ne). Per això l'etiqueta del client la pot posar un filtre i
la d'estat, tu.

### Com funcionen els filtres

Un filtre té **condicions** (qui l'envia, què diu l'assumpte o el cos, una
capçalera concreta) i **accions** (etiquetar, moure, marcar). Les regles que
convé saber:

- **S'executen de dalt a baix.** L'ordre de la llista importa. A Thunderbird, un
  filtre nou es posa al **principi** de la llista.
- **Un filtre no atura els següents.** Si el correu ha de quedar-se on l'ha
  deixat un filtre, aquest ha de portar l'acció *Atura l'execució dels filtres*.
  Sense això, un filtre general posterior pot desfer el que havia fet l'excepció.
- **Només es pot moure a una carpeta que ja existeix.** Cal crear les carpetes
  abans que els filtres.
- **«Arxivar» és moure a una carpeta.** No hi ha una acció d'arxivar a part; es fa
  amb una carpeta que es digui, per exemple, *Arxiu*.
- **Filtra pel que identifica el missatge**, no pel que s'hi sembla. Un filtre
  per remitent és més fiable que un per assumpte (un client pot escriure
  «factura» i el missatge no ser una factura de proveïdor). I pot ser massa
  fiable: el camp *De* es pot falsificar.

**Filtres locals i filtres del servidor.** Un filtre de Thunderbird s'executa al
teu ordinador: només funciona mentre Thunderbird és obert i connectat. Un filtre
de Gmail s'executa al servidor: funciona sempre, amb l'ordinador apagat, i
s'aplica a tots els dispositius.

## La llibreta d'adreces

Una **llibreta d'adreces** és una taula de contactes: nom, correu, empresa,
adreça postal, telèfon.

- Un **contacte** és una persona amb les seves dades.
- Una **llista** (de correu) és un grup de contactes amb un nom. Només guarda
  **adreces de correu**; les dades postals es queden al contacte.
- Si el compte està sincronitzat amb Google, hi pot haver **diverses llibretes**:
  la local i la de Google. Mira on desa el contacte abans de guardar-lo.

Una llista serveix per escriure a molta gent alhora. Quan ho fas, posa la llista
a **Cco**.

## L'agenda

L'agenda electrònica no és una llista de cites: és una eina compartida.

- **Calendaris múltiples**: un de personal, un d'equip, un de guàrdies. Es
  poden mostrar i amagar per separat.
- **Compartició**: qui pot veure què. Compte amb els detalls dels esdeveniments
  quan es comparteix amb tot un domini.
- **Esdeveniments recurrents**: la revisió trimestral d'un client s'introdueix un
  cop.
- **Convidats i disponibilitat**: veure els forats lliures de diverses persones
  abans de proposar una hora.
- **Recordatoris**: perquè un avís de dos dies abans val més que un de cinc
  minuts abans.

<Activitat num={10}>

## Activitat: Muntar la bústia de l'empresa

:::note Enunciat en format Word
Aquesta activitat també està disponible com a document per lliurar al Moodle: <a href="../activitats/Activitat-10-correu-configuracio-i-gestio.docx">Activitat-10-correu-configuracio-i-gestio.docx</a>
:::

### Context

L'Aleix, en una reunió d'equip, ha ensenyat la seva bústia projectada. Hi havia
6.284 missatges sense llegir. La Núria ha decidit que això s'acaba:

> «Vull que munteu la bústia de suport com Déu mana. Etiquetes, filtres i
> l'agenda de revisions trimestrals dels clients de manteniment. I ho vull
> documentat, perquè quan entri algú nou no li hàgim d'explicar tot un altre cop.»

Vallcorba Informàtica té quatre clients amb contracte de manteniment:

| Client | Persona de contacte | Adreça de correu |
|---|---|---|
| Gestoria Amat | Ferran Amat | `ferran@gestoriaamat.example` |
| Forn Cardús | Sílvia Cardús | `silvia@forncardus.example` |
| Escola Bressol El Cargol | Marta Grau | `direccio@elcargol.example` |
| Tallers Roure | Quim Roure | `quim@tallersroure.example` |

### Material

- **Thunderbird** i el teu compte del centre. Treballaràs amb el client
  d'escriptori, no amb Gmail web.
- **Guia ràpida de Thunderbird** (document a part): <a href="../material/s10/Guia-rapida-Thunderbird.docx">Guia-rapida-Thunderbird.docx</a>. Com configurar el compte, carregar els correus de prova,
  veure les capçaleres, crear filtres i fer servir la llibreta d'adreces.
- **correus-prova**: tretze correus `.eml` que han arribat a la bústia de suport
  entre el 22 i el 24 de novembre: <a href="../material/s10/correus-prova.zip">correus-prova.zip</a>. Són els que faràs servir per provar els filtres.
- **clients-renovacio.csv** de la sessió 9: empresa, persona de contacte, adreça i
  població dels clients. No hi ha codi postal ni correu: els correus són a la taula
  de dalt.

### Part 1 — Els elements d'un correu

Analitza les **capçaleres completes** de dos correus (a Thunderbird, **Ctrl+U**):

- El correu de prova 03 (la factura de DINVALLES).
- Un correu de veritat que hagis rebut al compte del centre. Si encara no tens el
  compte configurat, fes aquest punt després de la part 2.

De cadascun, identifica i explica amb el que veus:

1. El camp *De* i el camp *Reply-To*. Coincideixen? Hi ha *Reply-To*?
2. Quantes línies *Received* té, i de quin servidor a quin ha anat passant. En quin
   ordre s'han de llegir?
3. Quant ha trigat des que es va enviar fins que ha arribat.
4. Si porta adjunts, com hi apareixen.
5. Què diu la línia *Authentication-Results* (SPF, DKIM, DMARC).

Compara els dos correus: què té el correu real que no té el de prova, o a
l'inrevés?

Al lliurament copia només les línies que analitzes, no les capçaleres senceres:
les d'un correu real porten adreces i IP de persones que no han donat permís.

### Part 2 — Configurar el compte

Configura el compte del centre a Thunderbird seguint la guia ràpida.

Si l'assistent et proposa **Sign in with Thundermail**, no el facis servir: és un
servei propi de Thunderbird, no el compte del centre. Escriu el teu nom i l'adreça
del centre `@ies-sabadell.cat`.

Quan Google et demani permisos per a Thunderbird, **llegeix-los abans d'acceptar**.
Anota quins són i per a què creus que els necessita.

Després, a **Configuració del compte → Paràmetres del servidor**, anota la
**configuració exacta** que ha quedat: servidors, ports, xifratge i tipus
d'autenticació, tant d'entrada com de sortida.

Respon: si el mateix compte l'haguessis configurat amb POP3 en comptes d'IMAP, què
passaria quan el consultessis des del mòbil?

### Part 3 — El sistema d'etiquetes i filtres

Dissenya el sistema d'etiquetes i filtres per a la bústia de suport de Vallcorba
Informàtica. Ha de resoldre aquestes situacions reals:

| Situació | Què hauria de passar |
|---|---|
| Arriba un correu de la Gestoria Amat | S'etiqueta amb el client i queda visible: és client prioritari |
| Arriba una factura d'un proveïdor | Va a administració, no a suport |
| Arriba una alerta automàtica del sistema de còpies | Es mou a una carpeta d'arxiu, tret que digui que ha fallat. (Als filtres de Thunderbird, «arxivar» vol dir moure a una carpeta.) |
| Arriba un correu de la Sílvia Cardús (per exemple, a les 8 del matí: l'hora no es pot filtrar, el que importa és qui l'envia) | Es marca com a pendent d'acció |
| Arriba publicitat de fabricants | Fora de la vista |

Abans de tocar res, **escriu el disseny**: quines etiquetes tindràs, què vol dir
cadascuna, i quins filtres, amb quina condició i quina acció.

**Implementa'l de veritat i prova'l** amb els correus de prova:

1. Crea les etiquetes de Thunderbird (no facis servir les etiquetes de Gmail).
   Thunderbird en porta cinc de fàbrica (Important, Work, Personal, To Do, Later):
   fes servir les teves i, al disseny, digues què fas amb aquestes.
2. Crea a **Carpetes locals** una carpeta per als correus de prova i les carpetes
   de destí que necessitin els teus filtres (per exemple, Administració, Arxiu i
   Publicitat): un filtre no pot moure un correu a una carpeta que no existeix.
   Carrega-hi els tretze correus i comprova que Thunderbird en compta 13.
3. Crea els filtres per al compte **Carpetes locals** i executa'ls sobre aquesta
   carpeta. Els filtres nous es posen al principi de la llista i s'executen de
   dalt a baix: revisa'n l'ordre.
4. Comprova on ha anat a parar **cada un** dels tretze correus: a quina carpeta és,
   quines etiquetes porta i si té estrella. Apunta-ho en una taula de tretze
   files. Si algun no és on toca, corregeix el filtre, torna a carregar els
   correus i torna-ho a provar.

Quan el sistema funcioni, respon:

- Hi ha algun correu que no hagi agafat cap filtre? Què n'hauria de fer la persona
  que el rep?
- Obre les capçaleres de **tots** els correus que el teu sistema deixa marcats com a
  importants. Te'n pots refiar de tots? Per què?
- Els teus filtres funcionen si l'ordinador està apagat? I si els haguessis creat a
  Gmail web?

### Part 4 — La llibreta d'adreces

A la llibreta d'adreces de Thunderbird (la **Personal Address Book**, no la de
Google), crea un contacte per a cada persona de contacte dels quatre clients, amb
les dades que caldrien per a una carta de correspondència: nom, correu, empresa,
adreça i població (l'adreça i la població són al CSV de la sessió 9 i el correu, a
la taula de dalt). Agrupa'ls en una llista que es digui `Clients manteniment`.

**Compte:** el formulari de contacte no té cap camp «Empresa» a la vista. És a
**Propietats organitzatives (Organizational Properties)**, al final del
formulari. I la llista només guarda correus: les dades postals es queden al
contacte.

Les adreces dels clients són inventades i no arribarien enlloc. Per a la prova
d'enviament, crea una segona llista amb **tres companys de classe** i envia-hi un
correu posant la llista a **Cco**.

Explica en una frase per què amb Cco i no amb Per a.

### Part 5 — L'agenda

Crea un calendari de Google que es digui `Revisions trimestrals`. Pots fer-ho des
de Thunderbird, si l'has sincronitzat amb Google, o des de Google Calendar.

- Un esdeveniment recurrent per client, cada tres mesos.
- Un recordatori amb prou antelació per poder preparar la revisió.
- Compartit amb el teu company de taula i amb el professorat.

Guarda'l bé: a la sessió 11 el sincronitzaràs amb el mòbil.

### Part 6 — Documentar-ho

Escriu **una pàgina** explicant el sistema a algú que entri nou. Ha de poder
entendre, sense preguntar-te res, què vol dir cada etiqueta, què fa cada filtre i
**què ha de fer amb un correu que cap filtre reconeix**.

### Què has de lliurar

1. L'anàlisi de les capçaleres de la part 1.
2. Els permisos de Google, la configuració del compte i la resposta sobre POP3.
3. El disseny del sistema, les captures dels filtres i una taula amb els tretze
   correus (carpeta on acaba i etiquetes que porta) amb captures de la prova.
   També les respostes de la part 3.
4. Les llistes de contactes i la justificació del Cco.
5. El calendari de revisions.
6. La pàgina de documentació.

:::tip Ús de la IA
Permès. És especialment útil per a la part 6: dona-li el teu sistema d'etiquetes i
demana-li que el documenti per a algú que entra nou.

També la pots fer servir per posar a prova el teu sistema: explica-li les teves
regles i demana-li tres correus que el teu sistema classificaria malament.

Vigila una cosa: **la IA no sap com és la teva bústia**. Si li demanes un sistema
d'etiquetes sense donar-li les cinc situacions de la part 3, te'n donarà un de
genèric que no resol res.
:::

### Com s'avalua

| Nivell | Què vol dir |
|---|---|
| **Insuficient** | Els filtres no estan implementats, no cobreixen les cinc situacions o no hi ha captures de la prova amb els correus de prova |
| **Suficient** | El compte està configurat, els filtres estan implementats i provats, i la llibreta i el calendari estan fets |
| **Notable** | A més, la prova demostra que cada correu va on toca, inclosa l'alerta que diu que ha fallat. L'anàlisi de capçaleres identifica correctament el recorregut, el temps i l'adjunt, i les respostes sobre POP3 i Cco estan ben argumentades |
| **Excel·lent** | A més, el sistema separa l'estat (què cal fer) del client (de qui és), detectes les limitacions del teu propi sistema, i la documentació permetria a algú nou fer-lo servir sense preguntar res |

### Preguntes que et poden fer

- Al correu real que has analitzat, el camp *De* i el *Reply-To* eren iguals? Quan
  no ho són, què vol dir?
- Ensenya'm el filtre de les alertes de còpies. Què passa si l'alerta diu que ha
  fallat?
- Per què has enviat el correu a la llista amb Cco?
- Si demà entra un client nou, quants canvis has de fer al teu sistema?
- Amb POP3, què passaria quan miressis el correu al mòbil?

</Activitat>

## Per saber-ne més

<!-- Pendent: enllaços i lectures opcionals. -->

## Criteris d'avaluació

| Codi | Criteri | Tractament |
|---|---|---|
| 8.1 | Descriu els elements que componen un correu electrònic. | Principal |
| 8.2 | Analitza les necessitats bàsiques de gestió de correu i agenda electrònica. | Principal |
| 8.3 | Configura diferents tipus de comptes de correu electrònic. | Principal |
| 8.5 | Opera amb la llibreta d'adreces. | Principal |
| 8.6 | Treballa amb totes les opcions de gestió de correu electrònic (etiquetes, filtres, carpetes, entre d'altres). | Principal |
| 8.7 | Utilitza opcions d'agenda electrònica. | Reforç |
