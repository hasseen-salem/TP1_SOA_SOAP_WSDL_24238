# TP1 — SOAP et WSDL

**hassen salem — 24238 — SupNum — 2026–2027**

Les réponses distinguent l'analyse du code/contrat et les résultats attendus des observations réelles. Les observations initialement attendues sont complétées par les résultats réels ci-dessous. SoapUI n’a pas été exécuté ; le test équivalent a été réalisé avec curl. Les fichiers XML sont contrôlés localement avec lxml. Aucune réponse serveur n'est simulée.

## E1 — Q1 : Annotations JAX-WS

`@WebService` expose la classe comme service web. `@WebFault` associe l’exception métier à un élément de fault du contrat. `@WebMethod`, `@WebParam` et `@WebResult` précisent les opérations et noms XML.

## E1 — Q2 : Constructeurs vides

JAXB utilise un constructeur sans argument pour instancier les objets lors de la désérialisation XML, puis renseigne leurs champs. Les constructeurs avec arguments restent utiles dans le code métier.

## E2 — Q1 : Opérations et messages WSDL

Adresse : `http://localhost:8080/bib/EmpruntService`. `emprunterLivre` reçoit `idAdherent` et `isbn` et renvoie `emprunt` (numéro, dateRetour), ou la fault LivreIndisponible. `rendreLivre` reçoit `numeroEmprunt` et renvoie `penalite`. Le WSDL publié confirme les quatre messages `emprunterLivre`, `emprunterLivreResponse`, `rendreLivre`, `rendreLivreResponse`, et le message de fault `LivreIndisponibleException`.

## E2 — Q2 : Binding SOAP

Le binding JAX-WS par défaut est SOAP 1.1, document/literal (wrapped). Le WSDL généré confirme `soap:binding style="document"`, `soap:body use="literal"` et `soapAction=""`.

## E2 — Q3 : Types XSD

Le XSD généré confirme `isbn` et `dateRetour` en `xs:string`, puisque Java utilise `String`, et `penalite` en `xs:decimal`. La regex ISBN est une validation Java interne : elle ne devient pas automatiquement une restriction XSD.

## E2 — Q4 : Espaces de noms

Dans le mapping code-first par défaut, l’élément opération est qualifié par `http://supnum.mr/bib` ; les paramètres locaux `idAdherent` et `isbn` ne sont pas qualifiés. Le XSD généré ne spécifie pas elementFormDefault : les paramètres locaux sont non qualifiés. La requête curl A-etape2-curl a obtenu HTTP 200 ; SoapUI n'a pas été utilisé.

## E2 — Q5 : Pile des standards

Dans Raw, HTTP correspond à la ligne POST et aux en-têtes (Content-Type, SOAPAction), XML est la syntaxe du corps, SOAP définit Envelope/Header/Body/Fault. WSDL décrit les opérations, types, messages, binding et adresse. Les en-têtes et le corps de la réponse curl sont conservés ; aucun onglet Raw SoapUI n'a été observé.

## E3 — Q1 : Méthode HTTP POST

SOAP sur HTTP transmet une enveloppe XML au point d’accès avec POST. Le nom de l’opération est dans le Body, indépendamment de la sémantique CRUD de HTTP. GET ?wsdl sert ici à récupérer le contrat.

## E3 — Q2 : Header facultatif

Le jeton n’est pas traité par le service ; sans `mustUnderstand` (ou avec 0), un destinataire peut ignorer ce bloc inconnu. L'essai A-04 après redémarrage a obtenu HTTP 200 avec une réponse d'emprunt.

## E3 — Q3 : Version SOAP

Le service est lié à SOAP 1.1. Une enveloppe SOAP 1.2 envoyée avec le Content-Type SOAP 1.1 devrait être rejetée (Fault VersionMismatch possible). Avec `application/soap+xml`, un rejet HTTP 415 ou équivalent est possible. Observation : A-02 a donné curl 52 (Empty reply from server, aucun statut HTTP) ; A-02-content12 a donné HTTP 415. Aucun corps Fault VersionMismatch n'a été capturé.

## E3 — Q4 : Cinq erreurs du message

1. `soap:envelope` → `soap:Envelope` (casse et appariement).
2. Namespace `http://supnum.mr/bibliotheque` → `http://supnum.mr/bib`.
3. `bib:numero` → `numeroEmprunt` sans préfixe (nom et qualification du paramètre).
4. `</rendreLivre>` → `</bib:rendreLivre>` (appariement des balises).
5. Placer Header avant Body.

Les erreurs 1 et 4 rendent le document XML mal formé ; 2 empêche normalement la sélection de l’opération. Sans validation XSD, 3 peut conduire à un paramètre null ignoré par la version initiale de `rendreLivre` ; le Header après Body (5) peut être toléré ou ignoré par un parseur non strict, mais viole SOAP. Observations des variantes isolées A-erreur-1 à A-erreur-5 : respectivement absence de réponse HTTP (curl 52), HTTP 500, HTTP 200 (penalite=0), HTTP 500, HTTP 200 (penalite=0). Le message cumulant les cinq erreurs A-05 n'a reçu aucune réponse HTTP ; le message corrigé A-06 a reçu HTTP 200.

## E4 — Q1 : Faults et codes HTTP

Attendu pour l’ISBN invalide : `soap:Client`, `ISBN mal formé : 978-2-10`, HTTP 500. Pour le livre indisponible : `soap:Server` (mapping usuel d’une exception déclarée Metro), `Livre indisponible`, HTTP 500. Préfixes variables. Les essais A-07 et A-08 ont tous deux renvoyé HTTP 500, mais avec un corps vide. Les faultcodes et faultstrings indiqués restent donc théoriques.

## E4 — Q2 : Detail de la Fault

Le détail attendu (non observé dans la réponse vide A-08) contient l’élément `LivreIndisponible` du namespace bibliotheque `http://supnum.mr/bib`, avec `isbn` = `978-2-10-074444-4` et `retourPrevu` = `2026-12-02`. Le `wsdl:fault` du portType référence un message WSDL dont la part pointe vers l’élément XSD décrivant ces champs.

## E4 — Q3 : Client ou serveur

Une exception métier déclarée est normalement mappée par Metro sur `Server` en SOAP 1.1. Le serveur fonctionne, mais l’emprunt est impossible à cause de l’état du livre. On peut préférer `Client` pour signifier que répéter la même demande ne suffit pas ; ce choix reste discutable pour une indisponibilité temporaire. Le détail métier est plus précis que le seul faultcode.

## E4 — Q4 : mustUnderstand

Avec 1, le bloc inconnu destiné au récepteur doit être compris : une Fault `MustUnderstand` est attendue avant l’exécution métier. Avec 0, il peut être ignoré. A-09 (1) a renvoyé HTTP 500 avec corps vide ; A-04 (0), après redémarrage, a renvoyé HTTP 200. Le faultcode MustUnderstand n'a pas été observé.

## E4 — Q5 : Fault SOAP 1.2

SOAP 1.2 utilise `Code/Value` (`Sender` au lieu de `Client`), `Reason/Text` avec `xml:lang`, et `Detail` (majuscule). SOAP 1.1 utilise `faultcode`, `faultstring` et `detail`. Le fichier 03 est construit à la main comme demandé, non reçu d’un serveur ; lxml a confirmé qu’il est bien formé.

## E5 — Q1 : Analyse du contrat WSDL

L’opération est `emprunterLivre` dans `EmpruntPortType`. Le message de fault est `bib:LivreIndisponibleFault`, lié à l’élément `bib:LivreIndisponible`. L’action SOAP est `http://supnum.mr/bib/emprunterLivre`. Le WSDL ne déclare pas `rendreLivre`.

## E5 — Q2 : Signature de l’interface

Signature confirmée par wsimport (voir B-signature.txt) : `EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault;`. La signature a été extraite du fichier généré, sans modification de target/.

## E5 — Q3 : Type Java de dateRetour

Le type XSD `xs:date` se mappe normalement à `javax.xml.datatype.XMLGregorianCalendar` avec JAXB, contrairement à `String` en code-first. La génération réelle confirme ce type (voir B-type-date.txt).

## E5 — Q4 : Exception générée

Nom confirmé par la signature générée : `LivreIndisponibleFault`, issu du nom du `wsdl:message` de fault. Le bean détail est `LivreIndisponible`, issu de l’élément XSD. Les noms sont vérifiables dans B-sources-generees.txt ; ne jamais modifier `target/`.

## E6 — Q1 : WSDL publié

Avec `wsdlLocation`, le service doit publier le contrat fourni (Metro peut réécrire l’adresse du port). Le WSDL fourni contient bien `xs:pattern` dans `IsbnType` et `xs:date` pour `dateRetour` et `retourPrevu`. Le WSDL B-final.wsdl publié confirme la restriction ISBN et le type xs:date.

## E6 — Q2 : Qualification des paramètres

Oui : le contrat impose `elementFormDefault="qualified"`. Les enfants doivent être `bib:idAdherent` et `bib:isbn` (ou namespace par défaut équivalent). Le fichier 01 est conservé pour le code-first et 11 est sa variante qualifiée. La validation XSD locale confirme 01 non conforme et 11 conforme. Envoyer `SOAPAction: "http://supnum.mr/bib/emprunterLivre"`. B-non-qualifie a renvoyé HTTP 500 (corps vide) ; B-valide a renvoyé HTTP 200.

## E6 — Q3 : Validation du schéma

Sans `@SchemaValidation`, la méthode ne vérifie pas le format ISBN et le simple type généré est `String` : une réponse normale est attendue pour 978-2-10 avec paramètres qualifiés. Avec validation, la restriction XSD rejette cet ISBN ; une Fault de validation (typiquement `Client` en SOAP 1.1) est attendue. lxml rejette effectivement le payload 13 ; les essais Metro donnent HTTP 500 avec validation, HTTP 200 sans validation, puis HTTP 500 après restauration. Les corps des erreurs sont vides, donc aucun faultcode n'est confirmé.

## E6 — Q4 : Effet de wsdlLocation

Sans `wsdlLocation`, Metro doit reconstruire le contrat à partir des annotations et types générés. Le type de date peut rester `xs:date` via les annotations JAXB ; le motif ISBN risque de disparaître car le type Java est `String`. Le WSDL peut aussi externaliser le XSD. Les WSDL et XSD capturés confirment la disparition du motif ISBN sans wsdlLocation, le maintien de xs:date et l'externalisation du schéma. Le WSDL restauré contient de nouveau le motif ISBN.

## Conclusion — Q1 : Comparaison des approches

Le code-first expose deux opérations, contre une dans le contrat fourni. Le code-first mappe la date sur une chaîne et garde le motif ISBN dans Java ; le contract-first déclare `xs:date` et la restriction `IsbnType`. Les paramètres sont non qualifiés en A et qualifiés en B. La comparaison expérimentale des WSDL A-final et B-final confirme ces différences.

## Conclusion — Q2 : Évolution du contrat

En code-first, renommer le champ Java `dateRetour` sans annotation préservant son nom XML peut modifier le WSDL/XSD et casser les clients existants. En contract-first, le nom du champ est défini dans le WSDL ; une modification interne de code ne change pas le contrat tant qu’il est respecté.

## Conclusion — Q3 : Choix selon le contexte

Pour Paiement partagé entre Scolarité (.NET), Bibliothèque (PHP) et portail (Node.js), choisir contract-first : le WSDL/XSD est un contrat indépendant du langage, stable et partagé. Pour un prototype interne de deux jours avec un seul consommateur, code-first permet d’aller vite ; figer le contrat avant production.
## Complements experimentaux

Les observations mesurées ci-dessous priment sur les résultats attendus des réponses précédentes. Les corps et en-têtes HTTP sont conservés dans le dossier [`xml/reponses/execution-20261203T050551Z`](xml/reponses/execution-20261203T050551Z/observations.md).


Serveurs Metro 4.0.2 demarres et interroges avec curl. SoapUI non installe : le test de l’etape 2 a ete effectue avec curl, pas avec SoapUI. Aucun onglet Raw SoapUI n’a ete observe.

| Cas | HTTP | Reponse observee |
|---|---:|---|
| A-etape2-curl | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| A-01 | 200 | emprunterLivreResponse ; numero=E-2026-0813; dateRetour=2026-12-17 |
| A-02 | 000 | Corps non XML ou vide (voir fichier .txt) |
| A-02-content12 | 415 | Corps non XML ou vide (voir fichier .txt) |
| A-05 | 000 | Corps non XML ou vide (voir fichier .txt) |
| A-06 | 200 | rendreLivreResponse ; penalite=0 |
| A-erreur-1 | 000 | Corps non XML ou vide (voir fichier .txt) |
| A-erreur-2 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-erreur-3 | 200 | rendreLivreResponse ; penalite=0 |
| A-erreur-4 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-erreur-5 | 200 | rendreLivreResponse ; penalite=0 |
| A-07 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-08 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-09 | 500 | Corps non XML ou vide (voir fichier .txt) |
| A-04 | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| A-10 | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-non-qualifie | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-valide | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| B-indisponible | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-avec-validation | 500 | Corps non XML ou vide (voir fichier .txt) |
| B-sans-validation | 200 | emprunterLivreResponse ; numero=E-2026-0812; dateRetour=2026-12-17 |
| B-restaure-invalide | 500 | Corps non XML ou vide (voir fichier .txt) |

## WSDL et XSD observes

- A-initial : operations ['emprunterLivre', 'rendreLivre'], motif ISBN absent, type dateRetour ['xs:string'].
- A-final : operations ['emprunterLivre', 'rendreLivre'], motif ISBN absent, type dateRetour ['xs:string'].
- B-final : operations ['emprunterLivre'], motif ISBN ['97[89]-\\d-\\d{2,5}-\\d{2,6}-\\d'], type dateRetour ['xs:date'].
- B-sans-wsdlLocation : operations ['emprunterLivre'], motif ISBN absent, type dateRetour ['xs:date'].
- B-restaure : operations ['emprunterLivre'], motif ISBN ['97[89]-\\d-\\d{2,5}-\\d{2,6}-\\d'], type dateRetour ['xs:date'].

## Generation Java

```java
@WebMethod(action = "http://supnum.mr/bib/emprunterLivre")
    @WebResult(name = "emprunt", targetNamespace = "http://supnum.mr/bib")
    @RequestWrapper(localName = "emprunterLivre", targetNamespace = "http://supnum.mr/bib", className = "mr.supnum.bib.contrat.EmprunterLivre")
    @ResponseWrapper(localName = "emprunterLivreResponse", targetNamespace = "http://supnum.mr/bib", className = "mr.supnum.bib.contrat.EmprunterLivreResponse")
    public EmpruntType emprunterLivre(
        @WebParam(name = "idAdherent", targetNamespace = "http://supnum.mr/bib")
        String idAdherent,
        @WebParam(name = "isbn", targetNamespace = "http://supnum.mr/bib")
        String isbn)
        throws LivreIndisponibleFault
    ;

}
```

```text
4:import javax.xml.datatype.XMLGregorianCalendar;
23: *         <element name="dateRetour" type="{http://www.w3.org/2001/XMLSchema}date"/>
35:    "dateRetour"
43:    protected XMLGregorianCalendar dateRetour;
70:     * Gets the value of the dateRetour property.
74:     *     {@link XMLGregorianCalendar }
77:    public XMLGregorianCalendar getDateRetour() {
78:        return dateRetour;
82:     * Sets the value of the dateRetour property.
86:     *     {@link XMLGregorianCalendar }
89:    public void setDateRetour(XMLGregorianCalendar value) {
90:        this.dateRetour = value;
```

xmllint : XML bien forme

## Ecarts et limites

- SoapUI : non execute.
- A-07: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- A-08: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- A-09: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- A-10: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- B-indisponible: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- B-avec-validation: attendu ('500', 'Fault'), observe ('500', 'non-XML')
- B-restaure-invalide: attendu ('500', 'Fault'), observe ('500', 'non-XML')



## Confirmation des Faults par GitHub Actions

Exécution [47041156759](https://github.com/hasseen-salem/TP1_SOA_SOAP_WSDL_24238/actions/runs/47041156759) : succès sous Temurin Java 17 et 21, avec Metro 4.0.2 lancé directement par java et son classpath Maven. Les deux jobs donnent les mêmes résultats (curl retourne 0 dans les 15 essais, y compris les erreurs HTTP attendues).

| Cas | HTTP | Fault ou réponse observée |
|---|---:|---|
| A-etape2 | 200 | emprunterLivreResponse |
| A-01 | 200 | emprunterLivreResponse |
| A-02 | 500 | S:VersionMismatch — namespace SOAP 1.2 inattendu |
| A-02-content12 | 415 | Corps vide ou non XML |
| A-05 | 500 | S:Client — balise envelope au lieu de Envelope |
| A-06 | 200 | rendreLivreResponse |
| A-07 | 500 | S:Client — ISBN mal formé : 978-2-10 |
| A-08 | 500 | S:Server — Livre indisponible |
| A-09 | 500 | S:MustUnderstand — jeton non compris |
| A-10 | 500 | S:Client — Numéro d'emprunt inconnu : INVALIDE |
| A-04 | 200 | emprunterLivreResponse |
| B-non-qualifie | 500 | S:Client — idAdherent sans namespace |
| B-valide | 200 | emprunterLivreResponse |
| B-indisponible | 500 | S:Server — Livre indisponible |
| B-avec-validation | 500 | S:Client — cvc-pattern-valid pour 978-2-10 |

Les Faults attendues sont donc confirmées sur les deux JDK. Les réponses vides de la première exécution locale ne sont pas reproduites en CI. Le changement de méthode de lancement et d'environnement ne permet pas d'isoler formellement la cause locale ; aucun défaut du code métier n'est démontré. Les essais sans validation et sans wsdlLocation restent documentés dans la première campagne. Les corps SOAP et en-têtes bruts des nouveaux essais sont disponibles dans les artefacts de cette exécution. SoapUI reste non exécuté.
