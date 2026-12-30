---
title: "Redacció professional de correus i agents"
sidebar_label: "S11 · Redacció professional de correus i agents"
sidebar_position: 7
description: "Setmana 11 — Redacció professional de correus i agents"
---

import Activitat from '@site/src/components/Activitat';

# Setmana 11 — Redacció professional de correus i agents

**BA2 — Comunicació professional amb IA** · 3 h

## Objectius

En acabar la sessió has de ser capaç de:

1. Adequar el to i el registre d'un correu al destinatari.
2. Fer servir un agent d'IA amb el correu i l'agenda, i revisar el que proposa
   abans d'acceptar-ho.
3. Sincronitzar una agenda electrònica amb un dispositiu mòbil.
4. Explicar què li deixaries fer sol a un agent de correu i què no, a partir del
   que has vist que fa.

## Escriure correus que funcionen

Un correu professional té una feina: **que el destinatari faci una cosa concreta**
o que quedi informat d'una cosa concreta. Tot el que no serveixi a això sobra.

### L'assumpte

És el que decideix si s'obre i quan. Un assumpte útil diu **de què va i què cal
fer**:

| Dolent | Bo |
|---|---|
| «Consulta» | «Revisió trimestral Tallers Roure: proposta de dates» |
| «Urgent!!» | «Còpies de seguretat Gestoria Amat: aturades des de dijous» |
| «Re: Re: Re: Fwd: tema» | Un assumpte nou quan el tema ha canviat |

### L'estructura

Les tres primeres línies decideixen si el llegeixen sencer. Comença pel que
importa:

1. **Què passa o què necessites.** Una o dues frases.
2. **El context necessari.** Només el necessari.
3. **Què has de fer tu i què n'espero.** Amb data si n'hi ha.

Això és el contrari de com s'escriu a l'escola, on primer es contextualitza i al
final es conclou. En un correu de feina, la conclusió va primer.

### El to

El to no és amabilitat: és **adequació**. Amb els mateixos fets, cinc destinataris
necessiten cinc correus diferents.

| Destinatari | Què necessita |
|---|---|
| Client enfadat | Reconeixement primer, explicació després, i una acció amb data |
| Proveïdor | Concreció i referències. Cap floritura |
| Company d'equip | Directe, sense protocol |
| Superior | El resum primer, el detall a sota per si el vol |
| Client que no és tècnic | Sense sigles, sense supòsits, amb el «i ara què» clar |

:::warning El correu que no s'envia mai
Si un correu et surt escrit amb ràbia, l'has escrit bé: t'ha servit per pensar.
Ara esborra'l i escriu-ne un altre.

Cap correu escrit enfadat ha millorat mai una situació, i tots queden per escrit
per sempre.
:::

## La conversa lateral

És una tècnica que canvia molt com es treballa amb IA i que gairebé ningú fa
servir.

En comptes de demanar-li directament el correu final, obres **una conversa
prèvia** per preparar el terreny:

- Explicar-li la situació i demanar-li **què li falta saber** per escriure'l bé.
- Demanar-li que et digui **quins són els riscos** d'aquest correu: què podria
  entendre malament el destinatari.
- Demanar-li **tres enfocaments diferents** i triar-ne un abans de redactar res.
- Fer-li fer de destinatari: «ets el Quim Roure i reps aquest correu. Què penses?»

Aquesta última és especialment útil. Un model fent de client enfadat detecta
frases que sonen a excusa millor que tu, perquè tu ja saps què volies dir.

:::tip El flux que funciona
Conversa lateral per decidir **què** dius i **com** → conversa principal per
redactar-ho → tu per revisar-ho i signar-ho.
:::

## Agenda al mòbil

Sincronitzar l'agenda amb el mòbil no és una comoditat: en suport tècnic, és la
diferència entre saber que tens una visita a les onze i no saber-ho.

El que has d'entendre:

- **La sincronització és bidireccional.** El que crees al mòbil apareix a
  l'ordinador i al revés. Si esborres alguna cosa al mòbil, s'esborra a tot arreu.
- **Els protocols estàndard** (CalDAV per a agendes, CardDAV per a contactes)
  permeten sincronitzar amb serveis que no són del fabricant del telèfon.
- **Els conflictes existeixen.** Si dues persones modifiquen el mateix
  esdeveniment sense connexió, guanya l'últim que sincronitza.
- **Compte amb què comparteixes.** Un calendari compartit amb detalls visibles
  ensenya on ets i amb qui, i sovint amb quin client.

### Com es fa amb Google Calendar

- **Android:** el compte del centre s'afegeix al telèfon (Configuració →
  Comptes) i l'app Google Calendar el sincronitza sola. Dins l'app, al menú,
  tria quins calendaris es veuen.
- **iPhone:** pots instal·lar l'app Google Calendar, o afegir el compte de Google
  a Configuració → Calendari → Comptes. En aquest cas, el calendari arriba al
  calendari de l'iPhone per **CalDAV**.
- **Prova que funciona en els dos sentits:** crea un esdeveniment a l'ordinador i
  mira'l al mòbil; crea'n un al mòbil i mira'l a l'ordinador. Si només funciona en
  un sentit, no està sincronitzat: està copiat.

## Agents de correu

Un **agent** és un sistema que no només respon: **actua**. Se li dona un objectiu i
uns permisos, i executa passos per aconseguir-lo.

Aplicat al correu, un agent podria: llegir els missatges que arriben,
classificar-los, redactar esborranys de resposta, crear esdeveniments a l'agenda a
partir del que digui un correu, o obrir una incidència quan detecti un problema.

Això no és ciència-ficció: el Gemini del teu compte del centre ho fa. Escrivint
`@` a la caixa de text surten els **connectors** (Gmail, Google Calendar, Drive…):
són els permisos que li dones per llegir i actuar a les teves aplicacions. La
pregunta interessant no és si es pot fer, sinó **què li deixaries fer sol**.

### Com és un agent de veritat

Quan es prova amb una bústia de veritat, passen coses que convé conèixer:

- **Classifica bé.** Sol encertar què és urgent, què és publicitat i què és un
  intent de pesca (*phishing*).
- **Redacta respostes que prometen.** «Ara mateix et truco», «Confirmat, a la
  mateixa hora»: frases que comprometen l'empresa encara que no sàpiga si és
  veritat. Pot posar-hi informació interna que el client no hauria de veure.
- **Omple els forats.** Si el correu no diu quant dura una visita, se l'inventa.
  Si el client només proposa una hora, la tracta com una cita confirmada.
- **Demana confirmació abans d'actuar.** Abans de crear un esdeveniment mostra
  una targeta amb *Confirmar* i *Cancel·lar*. És on has de mirar amb lupa.
- **Falla.** De vegades respon «Sorry, something went wrong», o diu que no té
  accés a l'eina que acaba de fer servir. Les tasques grosses (tots els correus
  alhora) fallen més que les petites (un correu).

Res d'això vol dir que no serveixi: vol dir que **el que fa s'ha de revisar**, i
que revisar-ho bé és una feina de la persona.

| Tasca | Deixar-ho sol? | Per què |
|---|---|---|
| Classificar i etiquetar | Sí | Si s'equivoca, ho reetiquetes |
| Redactar un esborrany | Sí | El revises abans d'enviar |
| Crear un esdeveniment a l'agenda | Amb avís | Si s'equivoca de dia, hi ha un problema |
| Respondre automàticament un client | **No** | Un error el veu el client, no tu |
| Prometre una data d'intervenció | **No** | Compromet l'empresa |
| Esborrar correu | **No** | Irreversible |

El criteri és el mateix de sempre: **qui paga l'error i com de reversible és**.
Les tasques on l'error és barat i reversible es poden automatitzar; les que
comprometen l'empresa davant d'un tercer, no.

A la sessió 29 en muntaràs un de veritat. Avui n'has d'entendre el concepte i,
sobretot, on és el límit.

<Activitat num={11}>

## Activitat: Tres correus difícils

:::note Enunciat en format Word
Aquesta activitat també està disponible com a document per lliurar al Moodle: <a href="../activitats/Activitat-11-redaccio-de-correus-i-agents.docx">Activitat-11-redaccio-de-correus-i-agents.docx</a>
:::

### Context

L'Aleix ha marxat de vacances i t'ha deixat tres coses pendents. Totes tres són
delicades i totes tres s'han d'enviar avui.

### Situació 1 — El client enfadat

> **De:** Ferran Amat
> **Assumpte:** Inacceptable
>
> Dijous us vaig avisar que les còpies de seguretat donaven error. Avui és dilluns
> i ningú no ha vingut. Tenim la declaració trimestral la setmana vinent.
>
> Si dimecres això no està resolt, em replantejaré el contracte.

**El que saps:** l'avís va arribar dijous a les 19:40, fora d'horari. El dilluns al
matí un tècnic ha vist que el disc de còpies està ple. Es pot resoldre demà al
matí, però cal ampliar l'espai i això té un cost de 240 €, que no cobreix el
contracte. No s'ha perdut cap dada: les còpies antigues es conserven, però des de
dijous no se'n fan de noves.

### Situació 2 — La sol·licitud al proveïdor

Necessites demanar al proveïdor de material un pressupost urgent per a un disc de
4 TB, i que te'l serveixin abans de dimecres.

**El que saps:** amb aquest proveïdor teniu bona relació però us deuen dues
entregues que van arribar tard. La comanda és petita i no els prioritzarà.

### Situació 3 — La comunicació interna delicada

Has de comunicar a l'equip que a partir del mes vinent les incidències s'han de
registrar en un sistema de tiquets, i que ja no val avisar per WhatsApp.

**El que saps:** l'equip ho ha rebutjat dues vegades. El Dani Ntumba diu obertament
que és una pèrdua de temps. La decisió ve de gerència i no és negociable, però la
Núria no vol que soni a imposició.

### Part 1 — La conversa lateral

Per a **una** de les tres situacions (tria la que et sembli més difícil), fes una
conversa lateral amb la IA **abans** d'escriure res.

Has de fer-hi, com a mínim:

1. Explicar-li la situació i demanar-li **què li falta saber**.
2. Demanar-li **què podria sortir malament** amb aquest correu.
3. Demanar-li que **faci de destinatari** i et digui què pensaria.

Lliura la conversa sencera i **què has decidit canviar** arran d'ella.

Si la IA et pregunta coses que l'enunciat no diu (què va passar divendres, qui
decideix sobre els 240 €, si el tractes de tu o de vostè…), **pregunta-les al
professorat**, que fa de Núria. No t'inventis les respostes.

### Part 2 — Els tres correus

Escriu els tres correus. Cadascun amb assumpte, cos i una acció clara.

Itera amb la IA fins que et convencin. **Lliura les converses completes**, no
només el resultat.

### Part 3 — El que no diu la IA

Per a cada correu, respon:

- **Quina informació has decidit no posar-hi?** I per què.
- **Quina frase és la que més et jugues?**

### Part 4 — L'agent de correu

A la teva bústia del centre t'han arribat **vuit correus** amb «[S11]» a
l'assumpte: de clients, de proveïdors i de dins l'empresa. Treballa amb el
**Gemini del teu compte del centre**, no amb un compte personal.

Demana-li que els llegeixi, que els ordeni per urgència i que et proposi una
resposta per als que en necessitin. **No li demanis que les enviï.**

Revisa cada proposta i omple aquesta taula, una fila per correu:

| Correu | Urgència segons Gemini | Urgència segons tu | Què promet o s'inventa la resposta | L'enviaries? Què hi canviaries? |
|---|---|---|---|---|
| | | | | |

Busca sobretot el que compromet l'empresa: dates, trucades, confirmacions que no
has fet, o informació interna que el client no hauria de veure.

### Part 5 — L'agent d'agenda i el mòbil

Ara demana a Gemini que creï a Google Calendar els esdeveniments que surtin dels
correus. **Fes-ho d'un en un**: «Llegeix el correu [assumpte] i crea'n
l'esdeveniment». Si li'ls demanes tots alhora, sol fallar.

Gemini et mostra l'esdeveniment i et demana **Confirmar** o **Cancel·lar**. Abans
de triar, compara'l amb el correu:

- El dia i l'hora d'inici surten al correu?
- L'hora de fi i el lloc surten al correu, o se'ls ha inventat?
- És una cita confirmada o només una proposta del client?
- Hi ha algun correu que no hauria d'acabar a l'agenda?

Apunta-ho en una taula: per a cada correu, què t'ha proposat Gemini, què hi has
canviat, si ho has confirmat i per què.

**Sincronitza el calendari amb el mòbil** (l'app Google Calendar amb el compte del
centre) i comprova que hi surten els esdeveniments que has confirmat. Després
crea'n un des del mòbil i comprova que surt a l'ordinador. Fes-ne captura.

En acabar, **esborra els esdeveniments de prova tu mateix**, des de Google
Calendar: Gemini sovint diu que no els pot esborrar.

### Part 6 — Què li deixaries fer sol a un agent

Escriu **mig full** sobre què li deixaries fer sol a un agent de correu i agenda a
Vallcorba Informàtica i què no. Has de justificar el criteri, no fer una llista, i
fer servir **com a mínim dos errors que hagis vist a les parts 4 i 5**.

Inclou-hi **una tasca que et faci dubtar** i explica per què dubtes.

### Què has de lliurar

1. La conversa lateral i les decisions que n'han sortit.
2. Els tres correus finals i les converses que hi porten.
3. Les respostes de la part 3.
4. La taula de la part 4: el triatge i les respostes de Gemini, revisades.
5. La taula de la part 5, les captures de les targetes de confirmació i les de la
   sincronització amb el mòbil.
6. El mig full sobre l'agent.

:::tip Ús de la IA
Permès i central. Però **els tres correus els signes tu**. Si n'envies un amb una
frase que no t'has llegit, el problema serà teu i no del model.

A les parts 4 i 5, el que s'avalua és com revises el que fa la IA, no el que fa
la IA.
:::

### Com s'avalua

| Nivell | Què vol dir |
|---|---|
| **Insuficient** | Els correus són genèrics i no responen a les dades concretes de cada situació, no hi ha converses documentades, o les taules de les parts 4 i 5 no hi són |
| **Suficient** | Els tres correus són enviables i tenen assumpte, estructura i acció. Les taules de les parts 4 i 5 estan fetes i el calendari surt al mòbil |
| **Notable** | El to està adaptat a cada destinatari, la conversa lateral ha provocat un canvi real, i les taules detecten què s'inventa o promet l'agent |
| **Excel·lent** | A més, el correu al Ferran Amat reconeix el problema sense excusar-se i comunica el cost de 240 € sense amagar-lo, les respostes de la part 3 mostren decisions conscients sobre què no dir, i el mig full fa servir errors reals de l'agent per justificar el criteri |

### Preguntes que et poden fer

- Al correu del Ferran, on li dius que hi ha un cost de 240 €? Per què just aquí?
- L'avís va arribar fora d'horari. Ho has esmentat? Per què sí o per què no?
- Què et va dir la IA quan li vas demanar que fes de destinatari?
- La tasca de l'agent que et fa dubtar: què hauria de passar perquè t'hi decidissis?
- Quina resposta de Gemini no enviaries mai? Quina frase exactament?
- Quin esdeveniment vas cancel·lar o corregir, i per què?


</Activitat>

## Per saber-ne més

<!-- Pendent: enllaços i lectures opcionals. -->

## Criteris d'avaluació

| Codi | Criteri | Tractament |
|---|---|---|
| 8.4 | Connecta i sincronitza agendes de l'equip informàtic amb dispositius mòbils. | Principal |
| 8.7 | Utilitza opcions d'agenda electrònica. | Principal |
| 8.2 | Analitza les necessitats bàsiques de gestió de correu i agenda electrònica. | Reforç |
