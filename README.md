# TP1 — SOAP et WSDL

SupNum · Architecture SOA & Web Services · 2026–2027
Étudiant : hassen salem (24238)

Deux projets indépendants : A génère son WSDL depuis Java ; B génère son interface depuis le contrat WSDL avec wsimport. Les deux utilisent Metro 4.0.2 et le même endpoint. Ne jamais les lancer simultanément.

## Prérequis

JDK 17 (ou JDK compatible), Maven 3.9 recommandé, Git, curl, SoapUI, xmllint. Le compilateur Maven est explicitement fixé à 3.13.0 pour appliquer `release=17` ; les dépendances et le plugin exec suivent le PDF.

```bash
java -version
mvn -version
git --version
curl --version
xmllint --version
gh auth status
gh api user --jq .login
```

## A — Code-first

Depuis la racine, terminal 1 :

```bash
mvn -f emprunt-codefirst/pom.xml compile exec:java
```

Terminal 2, depuis la racine :

```bash
mkdir -p xml/reponses
curl -fsS 'http://localhost:8080/bib/EmpruntService?wsdl' -o xml/reponses/A.wsdl
curl -fsS 'http://localhost:8080/bib/EmpruntService?xsd=1' -o xml/reponses/A.xsd
```

Dans SoapUI : File → New SOAP Project, importer `http://localhost:8080/bib/EmpruntService?wsdl`, ouvrir emprunterLivre, saisir A-117 et 978-1-234-5678-9. Envoyer, inspecter Raw ; enregistrer manuellement la requête et réponse réelles. Ne pas renvoyer le même ISBN sans redémarrer le service : il devient indisponible.

Fonction shell pour conserver les vrais en-têtes et corps, y compris les Faults HTTP :

```bash
url=http://localhost:8080/bib/EmpruntService
post() {
  curl -sS -D "xml/reponses/$2.headers" -o "xml/reponses/$2.xml" \
    -w 'HTTP %{http_code}\n' -X POST "$url" \
    -H "Content-Type: ${4:-text/xml; charset=utf-8}" \
    -H "SOAPAction: \"${3:-}\"" --data-binary "@$1"
}
post xml/01-emprunter.xml A-01
post xml/02-emprunter-12.xml A-02
post xml/02-emprunter-12.xml A-02-content12 '' 'application/soap+xml; charset=utf-8'
post xml/05-rendre-errone.xml A-05
post xml/06-rendre-corrige.xml A-06
post xml/07-isbn-invalide.xml A-07
post xml/08-livre-indisponible.xml A-08
post xml/09-must-understand-1.xml A-09
post xml/10-numero-invalide.xml A-10
xmllint --noout xml/03-fault-sender-12.xml
```

Redémarrer A avant `post xml/04-must-understand-0.xml A-04` (ISBN disponible). Le fichier 05 est volontairement mal formé. Certains corps de réponse HTTP peuvent ne pas être XML ; ne pas les présenter comme des Faults XML. Pour tester l'étape 3 avant ajout de la vérification du numéro, utiliser le commit `E3-Q4` dans un worktree séparé (voir `git log --oneline`). Tester aussi les erreurs isolément avant l'étape 4 ; ne pas écraser les requêtes d'origine. Après l'étape 4, arrêter A avec Ctrl+C.

## B — Contract-first

```bash
mvn -f emprunt-contractfirst/pom.xml clean generate-sources
find emprunt-contractfirst/target/generated-sources/wsimport -name '*.java'
mvn -f emprunt-contractfirst/pom.xml compile
mvn -f emprunt-contractfirst/pom.xml exec:java
```

La version finale conserve `wsdlLocation` et `@SchemaValidation`. Pour vérifier les variantes, arrêter le serveur avant chaque modification, puis relancer `mvn ... compile exec:java`. Ne jamais modifier target/. Pour le test sans validation, commenter temporairement `@com.sun.xml.ws.developer.SchemaValidation` dans `EmpruntServiceImpl.java` et la restaurer ensuite. En terminal 2 (fonction `post` définie plus haut) :

```bash
action=http://supnum.mr/bib/emprunterLivre
curl -fsS "$url?wsdl" -o xml/reponses/B.wsdl
post xml/01-emprunter.xml B-non-qualifie "$action"
post xml/11-contract-emprunter.xml B-valide "$action"
post xml/12-contract-indisponible.xml B-indisponible "$action"
post xml/13-contract-isbn-invalide.xml B-invalide-avec-validation "$action"
# Après arrêt, suppression temporaire de SchemaValidation et relance :
post xml/13-contract-isbn-invalide.xml B-invalide-sans-validation "$action"
```

Pour comparer sans wsdlLocation, arrêter B, retirer temporairement l'attribut `wsdlLocation` et la virgule précédente (et désactiver temporairement SchemaValidation si le runtime l'exige, en le signalant). Relancer, récupérer le WSDL et suivre les éventuels `schemaLocation` vers les XSD :

```bash
curl -fsS "$url?wsdl" -o xml/reponses/B-sans-wsdlLocation.wsdl
```

Restaurer les deux annotations finales, redémarrer B, vérifier à nouveau le WSDL et le test invalide, puis arrêter. Comparer les fichiers et compléter les observations de `reponses.md` avec les vrais résultats. Les fichiers dans `xml/reponses/` sont à créer par les tests ; aucune réponse n'est préfabriquée.

## État des vérifications initiales

- Contrat, POM et messages XML contrôlés avec lxml ; `05-rendre-errone.xml` doit échouer au parsing.
- XSD interne du contrat compilé avec lxml : 11 et 12 conformes ; 01 (non qualifié) et 13 (ISBN incorrect) non conformes.
- `javac --release 17` a compilé les deux classes de données sans dépendance ; un test JDK isolé a vérifié leurs constructeurs, la regex ISBN et la conversion de date. Cela ne valide pas les endpoints.
- Maven/Metro et SoapUI indisponibles dans l'environnement initial ; compilation, wsimport, HTTP, Faults réelles et SoapUI restent à exécuter.
- Git local : 27 commits distincts correspondant aux 27 questions. Les validations et compléments ultérieurs doivent être committés séparément. Les commits locaux n’ont pas été poussés lors de leur création.

## Publication privée

Récupérer les 27 commits depuis le bundle fourni (le ZIP de rendu ne contient pas Git) :

```bash
git clone -b main TP1_SOA_SOAP_WSDL_24238.bundle TP1_SOA_SOAP_WSDL_24238
cd TP1_SOA_SOAP_WSDL_24238
# Le remote origin du clone désigne le bundle local :
git remote remove origin
```

Puis publier uniquement sur un nouveau dépôt :

```bash
gh auth status
# Si nécessaire : gh auth login
# Vérifier impérativement que ce login est hasseen-salem :
gh api user --jq .login
(
set -e
test "$(gh api user --jq .login)" = hasseen-salem
gh repo create TP1_SOA_SOAP_WSDL_24238 --private --source=. --remote=origin
# Publier chaque commit successivement, sans réécrire l'historique distant :
for commit in $(git rev-list --reverse main); do
  git push origin "$commit:refs/heads/main"
  test "$(git ls-remote origin refs/heads/main | cut -f1)" = "$commit"
done
git fetch origin
git branch --set-upstream-to=origin/main main
gh repo view --json nameWithOwner,visibility,defaultBranchRef
git rev-list --count main
git rev-list --left-right --count main...origin/main
git status --short
)
```

La boucle est destinée exclusivement à un dépôt neuf et vide ; elle s'arrête en cas d'échec. Aucun collaborateur n'est invité automatiquement.

## Rendu

Créer une archive des sources suivies par Git (aucun target/ ni .git) après vérifications :

```bash
git archive --format=zip --output=../TP1_Salem_Nom2.zip main
```

Remplacer Nom2 par le nom réel du binôme conformément au PDF ; aucun nom de binôme n'a été fourni.
