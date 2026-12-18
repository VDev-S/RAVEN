# RAVEN / REVERSE AUTH VISIBLE ENCRYPTION NETWORK

# RAVEN

**REVERSE AUTH VISIBLE ENCRYPTION NETWORK**

## Livre blanc

Une identité cryptographique de domaine, une clé privée conservée par le fournisseur de domaine, et une authentification réutilisable auprès des API.

> **PRINCIPE CENTRAL**
>
> Le fournisseur de domaine génère et conserve la clé privée RAVEN dans un HSM. Les services tiers récupèrent la clé publique via le DNS et vérifient les signatures émises par le service de signature du fournisseur.

**Auteur** : Vincent PEYTAVIN

Version 0.1 | 18 décembre 2026 | Proposition technique exploratoire

Document de conception - non normatif - soumis à revue cryptographique, opérationnelle et juridique.

---

## Statut du document

Ce livre blanc présente une proposition d’architecture pour RAVEN. Il ne décrit pas un produit existant, une certification, ni un standard approuvé par l’IETF. Les formats DNS, les échanges de délégation et certains paramètres cryptographiques ci-dessous sont des propositions de conception qui devront être spécifiés, testés et revus avant toute mise en production.

> **Règle de conception non négociable**
>
> La clé privée RAVEN du domaine est détenue par le fournisseur de domaine (ou par un fournisseur RAVEN explicitement désigné), conservée dans un module matériel de sécurité et jamais remise au client ni au fournisseur d’API.
>
> Le domaine ne publie que la clé publique. Le fournisseur de domaine réalise les opérations de signature à distance.

## Résumé exécutif

Les intégrations API reposent aujourd’hui souvent sur des secrets propres à chaque fournisseur : clés API, jetons statiques, secrets d’application et procédures de rotation. Cette multiplication crée une charge opérationnelle et augmente le nombre de secrets qui peuvent être copiés dans un dépôt de code, un fichier de configuration, un journal ou un système de déploiement.

RAVEN propose de rattacher l’identité technique d’une organisation à son nom de domaine. Le fournisseur de domaine crée une paire de clés par domaine, conserve la clé privée dans un HSM et publie la clé publique dans le DNS, sous une zone protégée par DNSSEC. Lorsqu’une application souhaite appeler une API compatible, elle obtient du fournisseur de domaine une signature cryptographique liée à la requête. Le fournisseur d’API vérifie cette signature à l’aide de la clé publique publiée et applique ses propres règles d’autorisation.

Le résultat visé n’est pas l’absence de toute authentification. C’est la suppression des clés API statiques distinctes à gérer chez chaque fournisseur de service. La confiance cryptographique est rattachée au domaine et gérée par le fournisseur de domaine ; chaque service conserve la décision finale d’autoriser ou non un domaine, un périmètre et une opération.

> **La contrainte technique majeure**
>
> Puisque le client ne possède pas la clé privée, il ne peut pas signer localement et hors ligne. Il doit solliciter un service de signature distant opéré par le fournisseur de domaine. Ce service doit authentifier le serveur demandeur et vérifier les autorisations avant chaque signature. Sans ce contrôle, RAVEN deviendrait un oracle de signature ouvert : toute personne connaissant un domaine pourrait tenter de signer en son nom.

## Sommaire

1. Vision, objectifs et limites
2. Acteurs et modèle de confiance
3. Architecture cryptographique et publication DNS
4. Parcours complet : activation, inscription et appels API
5. Signature des requêtes et vérification
6. Autorisation du serveur appelant sans clé API par fournisseur
7. Gestion des clés et sécurité du HSM
8. Menaces, attaques et mesures de défense
9. Cycle de vie, révocation et continuité de service
10. Confidentialité, gouvernance et responsabilités
11. Déploiement progressif et critères de conformité
12. Limites ouvertes et décisions à prendre

Annexes : exemples, glossaire et références

---

## 1. Vision, objectifs et limites

### 1.1 Vision

RAVEN part d’une idée simple : une organisation qui possède un nom de domaine dispose déjà d’un identifiant global, stable et vérifiable. Au lieu de distribuer une clé API distincte pour chaque service, elle s’appuie sur une identité cryptographique de domaine, administrée par son fournisseur de domaine. Un fournisseur d’API peut ainsi reconnaître le domaine, vérifier une preuve d’origine et décider de l’accès selon son propre modèle commercial et fonctionnel.

### 1.2 Objectifs

- Éviter la création, la copie et la rotation manuelles d’une clé API statique pour chaque fournisseur compatible.
- Conserver la clé privée RAVEN hors de l’infrastructure du client et des fournisseurs d’API.
- Permettre à chaque service de vérifier les signatures de manière indépendante, à partir de la clé publique du domaine publiée dans le DNS.
- Lier chaque signature à un fournisseur destinataire, à une audience, à un périmètre d’autorisation et à une requête précise.
- Permettre la révocation centrale d’un domaine, d’un serveur appelant ou d’une intégration.
- S’appuyer autant que possible sur des standards existants plutôt que de réinventer la signature HTTP ou la validation DNS.

### 1.3 Ce que RAVEN ne cherche pas à faire

- Remplacer TLS : les échanges restent chiffrés en HTTPS.
- Remplacer l’autorisation métier du fournisseur d’API : une signature valide prouve l’origine cryptographique, pas le droit d’utiliser toutes les fonctionnalités.
- Identifier automatiquement une personne physique : le domaine identifie une organisation ou un espace administratif, pas nécessairement l’individu qui déclenche l’appel.
- Faire du hash une preuve de possession : une empreinte de clé sert à l’identifier, mais seule une signature vérifiée prouve qu’une opération a été réalisée avec la clé privée correspondante.
- Promettre une authentification sans aucune identité secondaire : le serveur doit encore être autorisé à demander au fournisseur de domaine de signer.

### 1.4 Vocabulaire

| Terme | Définition |
|---|---|
| Fournisseur de domaine | Registrar, bureau d’enregistrement ou acteur mandaté qui gère le domaine et opère le service RAVEN. |
| Fournisseur DNS | Opérateur des serveurs DNS faisant autorité. Il peut être distinct du registrar. |
| Clé RAVEN | Paire de clés propre à un domaine ; la clé privée reste chez le fournisseur RAVEN et la clé publique est publiée dans le DNS. |
| Service RAVEN de signature | Composant distant qui signe les preuves après contrôle des autorisations. |
| Fournisseur d’API | Service tiers auquel le client souhaite accéder, par exemple un service d’envoi d’e-mails. |
| Grant / délégation | Autorisation accordée par l’administrateur du domaine à un fournisseur d’API et à certains périmètres. |
| Workload | Application, processus, conteneur ou serveur qui effectue les appels API. |

## 2. Acteurs et modèle de confiance

RAVEN repose sur quatre acteurs principaux. Les séparer permet de limiter les responsabilités et de rendre le système auditable.

| Acteur | Responsabilité | Ce qu’il ne doit jamais faire |
|---|---|---|
| Administrateur du domaine | Active RAVEN, approuve les intégrations, définit les scopes et révoque les délégations. | Ne reçoit pas la clé privée RAVEN ; ne la copie pas dans ses applications. |
| Fournisseur de domaine / RAVEN | Génère et conserve la clé privée par domaine dans un HSM ; publie la clé publique ; fournit le service de signature. | Ne signe pas des requêtes sans authentifier le workload et vérifier la délégation. |
| Client API / workload | Demande une signature pour une requête précise et la transmet au fournisseur d’API. | Ne stocke pas la clé privée du domaine ; ne réutilise pas des signatures expirées. |
| Fournisseur d’API | Enregistre le domaine, vérifie la clé et la signature, applique ses règles métier et ses quotas. | Ne reçoit ni la clé privée ni un droit général de signature sur le domaine. |

### 2.1 Registrar et fournisseur DNS : deux rôles parfois distincts

Le registrar enregistre le nom de domaine auprès du registre et gère le contrat avec son titulaire. Le fournisseur DNS héberge souvent la zone et répond aux requêtes DNS. Ces deux rôles peuvent être assurés par la même entreprise, mais ce n’est pas obligatoire. Dans le modèle RAVEN décrit ici, le fournisseur de domaine (le registrar auprès duquel le domaine est enregistré) est le dépositaire de la clé privée RAVEN : il la génère et la conserve dans son HSM. Si la zone DNS est hébergée par un opérateur distinct, le registrar lui transmet uniquement les données publiques à publier, au moyen d’une interface sécurisée ou d’une délégation contrôlée. La clé privée RAVEN ne doit pas être transférée au fournisseur DNS ni au client. Un service RAVEN tiers ne pourrait remplacer le registrar qu’en cas de désignation explicite et d’une délégation contractuelle distincte ; ce n’est pas le modèle par défaut de cette version.

> **Décision d’architecture**
>
> Le fournisseur RAVEN est l’autorité de signature du domaine. Si le DNS est hébergé ailleurs, une interface sécurisée de publication DNS ou une délégation de zone devra relier les deux opérateurs. Il ne faut pas supposer que le registrar contrôle automatiquement la zone DNS.

### 2.2 Modèle de confiance en une phrase

Le fournisseur d’API fait confiance à la clé publique du domaine parce qu’elle est publiée dans un DNS validé par DNSSEC ; il fait confiance à une requête parce qu’elle est signée par la clé privée correspondante, utilisée exclusivement par le service RAVEN du fournisseur de domaine ; il n’accorde l’accès que si une délégation valide et les règles locales le permettent.

## 3. Architecture cryptographique et publication DNS

### 3.1 Une paire de clés par domaine

À l’activation, le fournisseur RAVEN génère une paire de clés asymétriques distincte pour le domaine. La clé privée est créée dans un HSM ou un service cryptographique matériel équivalent, avec exportation interdite. Le fournisseur conserve un identifiant interne de clé (key handle), les métadonnées et les politiques d’usage ; il n’expose jamais la matière secrète.

La clé publique est publiée dans la zone DNS du domaine. Une empreinte SHA-256 de la clé publique peut être calculée et stockée par les fournisseurs d’API pour accélérer la comparaison et détecter un changement. Cette empreinte n’est pas une clé secrète et ne remplace jamais la vérification d’une signature.

### 3.2 Ne pas détourner DNSKEY

Le champ DNSKEY est réservé aux clés participant à DNSSEC. Le RFC 4034 précise que DNSKEY ne doit pas servir à publier des clés publiques applicatives sans lien direct avec l’infrastructure DNS [2]. Pour un prototype RAVEN, un enregistrement TXT dédié est donc plus approprié. À terme, un type de ressource DNS propre à RAVEN pourrait être proposé à l’IANA, après spécification et procédure d’enregistrement.

### 3.3 Enregistrement DNS proposé pour le prototype

*Exemple illustratif - format non normatif*

```
_raven.exemple.com. 300 IN TXT "v=RAVEN1; alg=Ed25519; kid=2026-01; pub=<cle-publiquebase64url>"
```

*Le nom d’enregistrement, le format, la taille et la politique de publication doivent être finalisés par une spécification. Le TTL de 300 secondes est illustratif et ne constitue pas une valeur obligatoire.*

### 3.4 DNSSEC : authentifier la publication

DNSSEC permet à un résolveur validant de vérifier l’origine et l’intégrité des enregistrements DNS grâce à une chaîne de signatures. RAVEN devrait exiger un enregistrement DNSSEC valide en production. Une réponse « indéterminée », « bogus », une chaîne rompue ou une signature expirée ne doit pas être interprétée comme une validation réussie. DNSSEC n’apporte pas la confidentialité du contenu DNS et n’empêche pas un titulaire de domaine ou un compte registrar compromis de modifier volontairement la zone.

### 3.5 Séparer les clés RAVEN et DNSSEC

| Clé | Utilité | Détenteur |
|---|---|---|
| Clés DNSSEC (KSK/ZSK selon le modèle) | Signer les RRsets DNS et établir la chaîne de confiance DNS. | Opérateur DNS faisant autorité. |
| Clé privée RAVEN | Signer des assertions d’identité et des requêtes API au nom du domaine. | Fournisseur RAVEN, dans un HSM. |
| Clé publique RAVEN | Permettre aux fournisseurs d’API de vérifier les signatures. | Publique, publiée dans le DNS. |
| Clés de workload | Identifier le serveur ou processus autorisé à demander une signature. | Gérées par une plateforme d’identité de workload ; distinctes de la clé RAVEN. |

> **Principe de séparation**
>
> La compromission d’une clé DNSSEC ne doit pas révéler la clé privée RAVEN. La compromission d’un workload ne doit pas permettre d’extraire la clé privée RAVEN ni de signer pour d’autres domaines ou d’autres scopes.

## 4. Parcours complet : activation, inscription et appels API

### 4.1 Activation du domaine

1. Le titulaire active RAVEN dans le tableau de bord de son fournisseur de domaine et accepte les conditions de garde de clé et de signature à distance.
2. Le fournisseur RAVEN vérifie que le compte est autorisé à gérer le domaine. Pour les opérations sensibles, il applique une authentification renforcée et, idéalement, une validation à deux personnes pour les organisations.
3. Le fournisseur génère la paire de clés RAVEN dans le HSM, crée un identifiant de clé et associe la clé à un domaine exact, normalisé et enregistré.
4. Il publie la clé publique dans le DNS, active ou contrôle la validation DNSSEC et attend que l’enregistrement soit visible et validable depuis plusieurs résolveurs.
5. Le domaine passe à l’état « RAVEN actif » uniquement après vérification de bout en bout.

### 4.2 Enregistrement auprès d’un fournisseur d’API

Exemple : un client souhaite utiliser un service d’envoi d’e-mails. Il saisit simplement exemple.com dans le portail du fournisseur d’API. Celui-ci découvre l’enregistrement RAVEN, valide DNSSEC, récupère la clé publique et calcule son empreinte.

La découverte de la clé ne suffit pas à autoriser l’usage du service. Le fournisseur d’API doit obtenir un consentement explicite de l’administrateur du domaine. Le parcours conseillé est une redirection vers le fournisseur RAVEN, comparable à une autorisation fédérée : le titulaire voit le nom du fournisseur d’API, les permissions demandées, la durée, les quotas et les données concernées, puis approuve ou refuse.

6. Le fournisseur d’API crée une demande d’inscription avec un identifiant de client, une audience, des scopes et un challenge aléatoire.
7. L’administrateur est redirigé vers le fournisseur RAVEN, s’authentifie et confirme l’intégration.
8. Le fournisseur RAVEN crée une délégation limitée et la lie à la clé RAVEN du domaine. Il peut émettre une attestation de délégation signée et un identifiant de grant.
9. Le fournisseur d’API enregistre le domaine, le key ID, l’empreinte de clé publique, l’identifiant de délégation, les scopes, l’état et l’expiration.

### 4.3 Appel API en production

10. Le workload prépare la requête HTTP complète et calcule son empreinte de contenu.
11. Il demande au service RAVEN une signature pour cette requête, en indiquant le domaine, le grant, le fournisseur destinataire, le scope, le nonce et les composants HTTP à couvrir.
12. Le service RAVEN authentifie le workload, vérifie la délégation et les contraintes de politique, puis demande au HSM de signer la représentation canonique de la requête.
13. Le workload transmet l’appel et la signature au fournisseur d’API.
14. Le fournisseur d’API valide la signature avec la clé publique DNS, vérifie la fraîcheur, le nonce, l’audience, le grant et les scopes, puis applique ses règles métiers.

### 4.4 Vue simplifiée des échanges

| Étape | Échange | Résultat attendu |
|---|---|---|
| A | Titulaire → Fournisseur RAVEN | Activation du domaine et approbation de l’intégration. |
| B | Fournisseur RAVEN → DNS | Publication de la clé publique et mise à jour signée DNSSEC. |
| C | Fournisseur d’API → DNS | Découverte de la clé publique et validation DNSSEC. |
| D | Workload → Service RAVEN | Demande de signature avec identité du workload et contexte complet. |
| E | Service RAVEN → HSM | Signature protégée par la clé privée du domaine. |
| F | Workload → API tierce | Requête HTTP accompagnée de la signature RAVEN. |
| G | API tierce → DNS / cache / politique locale | Vérification cryptographique et décision d’autorisation. |

## 5. Signature des requêtes et vérification

### 5.1 Réutiliser les standards HTTP

Le RFC 9421 « HTTP Message Signatures » fournit une base standard pour signer des composants d’un message HTTP et permettre au destinataire de vérifier qu’ils n’ont pas été modifiés [4]. Le RFC 9530 définit notamment Content-Digest pour calculer l’empreinte du contenu HTTP ; cette empreinte peut elle-même être couverte par la signature [5]. RAVEN devrait s’appuyer sur ces formats et ne définir que les paramètres propres à l’identité de domaine, à la délégation et à la découverte de clé.

### 5.2 Données à lier à la signature

- Méthode HTTP, autorité (host), chemin et paramètres qui déterminent la ressource cible.
- Empreinte du corps de requête (Content-Digest).
- Domaine RAVEN et identifiant de clé (kid).
- Identifiant du fournisseur destinataire ou audience, afin d’empêcher l’usage de la preuve auprès d’un autre service.
- Identifiant de délégation/grant et scope demandé.
- Date de création, date d’expiration courte, nonce unique et identifiant de requête.
- Éventuellement identifiant de workload ou confirmation d’une clé de possession du workload.

### 5.3 Exemple illustratif d’en-têtes

*Exemple conceptuel - syntaxe et paramètres RAVEN à normaliser*

```http
POST /v1/messages HTTP/1.1
Host: api.mailprovider.example
Content-Type: application/json
Content-Digest: sha-256=:<digest-base64>:
Raven-Domain: exemple.com
Raven-Grant: grant_7f31...
Raven-Audience: api.mailprovider.example
Signature-Input: sig1=("@method" "@authority" "@path" "content-digest" "raven-domain" "raven-grant"
"raven-audience");created=...;expires=...;nonce="...";keyid="raven:exemple.com#2026-01"
Signature: sig1=:<signature-base64>:
```

*Ne pas déployer cet exemple comme un format propriétaire isolé. Le profil RAVEN devra préciser la sérialisation canonique, les composants obligatoires, l’algorithme, le traitement des en-têtes répétés et les règles de compatibilité RFC 9421.*

### 5.4 Vérification côté fournisseur d’API

15. Refuser les requêtes ne présentant pas les composants signés obligatoires ou ne correspondant pas à la méthode, à l’hôte et au chemin reçus.
16. Résoudre le nom de domaine et récupérer la clé publique RAVEN ; valider la chaîne DNSSEC avec un résolveur validant.
17. Vérifier l’algorithme, le key ID, la signature et l’état connu de la clé (active, en rotation ou révoquée).
18. Vérifier l’horodatage, la fenêtre d’expiration, le nonce et l’absence de rejeu dans le cache de nonces.
19. Vérifier que l’audience correspond exactement au service qui reçoit la requête, puis que le grant autorise le scope demandé.
20. Appliquer les contrôles métier habituels : compte actif, plan, quotas, limites d’envoi, droits du tenant et règles anti-abus.

> **Ne pas confondre authentification et autorisation**
>
> Une signature RAVEN valide prouve que le service RAVEN a signé une demande pour le domaine considéré. Elle ne signifie pas automatiquement que l’appelant peut envoyer un nombre illimité d’e-mails ou accéder à toutes les fonctions. La décision finale reste chez le fournisseur d’API.

## 6. Autorisation du serveur appelant sans clé API par fournisseur

### 6.1 Le problème du service de signature distant

C’est le point critique imposé par la conservation de la clé privée chez le fournisseur de domaine. Le serveur du client ne possède pas cette clé et ne peut pas calculer lui-même la signature RAVEN. Il appelle donc le service de signature du fournisseur de domaine. Si ce service signait toute demande portant le nom exemple.com, sans vérifier l’identité du demandeur, un attaquant pourrait usurper le domaine simplement en le connaissant.

Il faut donc distinguer deux autorisations : (1) l’administrateur du domaine autorise un fournisseur d’API à utiliser certains scopes ; (2) le fournisseur RAVEN autorise un workload précis à demander des signatures pour ce domaine et ces scopes. Ces deux niveaux évitent qu’une délégation destinée à un service soit détournée par une application inconnue.

### 6.2 Modèle recommandé : identité de workload fédérée

Pour ne pas réintroduire une clé API statique à gérer chez chaque fournisseur, le service de signature devrait accepter des identités de workloads établies par une infrastructure reconnue. Deux familles sont particulièrement pertinentes : SPIFFE/SPIRE pour fournir une identité de service courte durée et vérifiable ; ou la fédération d’identité de workload d’un cloud (OIDC) lorsque l’application s’exécute dans un environnement qui l’expose. SPIFFE définit des identifiants de workload et des documents d’identité vérifiables, notamment X.509-SVID et JWT-SVID [6].

Dans ce modèle, le workload s’authentifie une fois auprès du fournisseur RAVEN via son identité d’exécution. Le fournisseur RAVEN associe cette identité au domaine et aux grants autorisés. Le workload ne reçoit jamais la clé privée RAVEN et ne doit pas recevoir un secret long terme par API tierce.

### 6.3 Options selon l’environnement

| Environnement | Mécanisme suggéré | Remarque |
|---|---|---|
| Kubernetes / microservices | SPIFFE/SPIRE avec X.509-SVID et mTLS vers le service RAVEN. | Identité du processus renouvelée automatiquement ; autorisation liée au namespace, service account et workload. |
| Cloud public | Fédération OIDC / identité de workload du fournisseur cloud. | Le fournisseur RAVEN vérifie l’émetteur, l’audience et les claims autorisés. |
| Serveur dédié ou VPS | Agent RAVEN enrôlé une fois, avec certificat client ou identité machine courte durée. | Une étape de bootstrap est nécessaire ; cette identité n’est pas une API key de fournisseur de service. |
| Environnement local de développement | Connexion interactive forte et jeton de développement limité dans le temps. | Ne pas réutiliser ce mode en production. |

### 6.4 Réduction de la friction utilisateur

L’objectif d’expérience reste : l’utilisateur saisit son domaine sur le service d’API et valide une autorisation chez son fournisseur de domaine. Ensuite, le SDK ou agent RAVEN de son infrastructure récupère automatiquement les signatures nécessaires. Il n’a pas à copier une clé secrète dans le portail du fournisseur d’API. Les mécanismes de workload identity doivent autant que possible être fournis par la plateforme d’hébergement ou installés avec l’agent.

> **Limite à annoncer honnêtement**
>
> RAVEN peut supprimer les clés API statiques propres à chaque fournisseur. Il ne peut pas supprimer toute preuve d’identité entre le workload et le service qui détient la clé privée. Une identité de workload ou une session d’administration fortement protégée reste indispensable pour fermer le service de signature aux tiers.

## 7. Gestion des clés et sécurité du HSM

### 7.1 Génération et garde

- Générer une clé distincte pour chaque domaine dans un HSM ou module cryptographique répondant aux exigences de sécurité retenues.
- Interdire l’exportation de la clé privée ; les applications métier n’accèdent qu’à une opération de signature autorisée.
- Isoler les tenants et les domaines : droits d’accès, identifiants de clés, politiques et journaux distincts.
- Séparer les rôles d’administration HSM, d’exploitation RAVEN, de support client et d’approbation de délégation.
- Mettre en place une double validation pour les opérations critiques : récupération, changement de politique, transfert de domaine ou révocation d’urgence.
- Auditer les opérations de signature avec des logs horodatés, inviolables et protégés contre l’altération.

Les recommandations NIST SP 800-57 fournissent un cadre de gestion du cycle de vie des clés, de leur protection, de leur sauvegarde et de leur révocation [7]. La conformité à un niveau précis de validation FIPS 140 ou à une certification équivalente devra être définie selon le marché et le niveau de risque visé ; ce livre blanc ne prétend pas attribuer une certification à une solution future.

### 7.2 Algorithmes et agilité

Pour un premier profil, Ed25519 constitue un candidat moderne pour les signatures, sous réserve de confirmer son encodage, sa prise en charge par les HSM retenus et son intégration exacte dans le profil HTTP. Les algorithmes devront être identifiés explicitement et versionnés. Le protocole doit prévoir un mécanisme d’agilité cryptographique afin de permettre une migration si un algorithme devient obsolète ou si des exigences post-quantiques s’imposent.

### 7.3 Pas de dérivation globale simpliste

Il est déconseillé de dériver toutes les clés de domaines à partir d’une unique clé maîtresse qui, en cas de compromission, permettrait de reconstruire les identités de tous les clients. La préférence est à la génération de clés par domaine, protégées par le HSM et des contrôles d’accès par handle. Si une architecture de dérivation est retenue pour des raisons opérationnelles, elle doit être confinée dans un HSM, analysée formellement et conçue pour limiter l’impact d’une fuite.

### 7.4 Limitation de l’oracle de signature

- Le service signe uniquement des requêtes conformes au profil RAVEN ; il ne propose pas une API générique « signe ces octets ».
- Chaque opération exige un workload authentifié et un grant actif.
- Le service contrôle audience, domaine, scope, endpoint, méthode, taille de corps, fréquence, région et durée.
- Les signatures ont une durée très courte et un nonce unique ; les demandes identiques ou anormales sont bloquées.
- Les seuils d’appels, budgets cryptographiques et circuits de protection évitent qu’un domaine ou client épuise les capacités HSM.

## 8. Menaces, attaques et mesures de défense

Le tableau ci-dessous présente les principaux scénarios à couvrir dans l’analyse de risques. Il ne remplace pas un audit indépendant, un modèle formel de protocole ou un test d’intrusion.

| Menace | Impact potentiel | Mesures de défense prioritaires |
|---|---|---|
| Compromission du compte registrar | Prise de contrôle de la zone, de l’identité RAVEN ou des grants. | MFA résistante au phishing/passkeys, verrouillage de transfert, alertes, délais de sécurité, validation à deux personnes. |
| Compromission du fournisseur RAVEN | Signature frauduleuse pour plusieurs domaines. | HSM, séparation stricte des tenants, contrôles d’accès, double contrôle, surveillance, clés par domaine, plan de réponse incident. |
| Vol d’identité du workload | Demande de signatures au nom du domaine. | SPIFFE/OIDC, courte durée de vie, audience stricte, attestation environnement, révocation et politique par workload. |
| Rejeu d’une requête signée | Répétition d’un ordre valide (ex. renvoi d’email). | Nonce unique, cache anti-rejeu distribué, created/expires courts, idempotency key métier. |
| Attaque DNS / empoisonnement | Clé publique falsifiée ou absence de mise à jour visible. | DNSSEC obligatoire, résolveurs validants, fail closed, surveillance de changement et cache cohérent. |
| Détournement d’audience | Signature valide utilisée sur un autre service. | Signer et vérifier l’audience exacte, l’autorité HTTP et le grant lié au fournisseur. |
| Fuite de signature / jeton | Réutilisation d’une preuve interceptée. | TLS partout, durée courte, signature liée à la requête et nonce, protection des logs. |
| Mauvaise configuration de scope | Accès trop large pour une intégration. | Scopes minimaux, consentement explicite, quotas, expiration, revue périodique. |
| Transfert ou expiration du domaine | Ancien fournisseur pouvant encore signer ou clé devenue obsolète. | Révocation au transfert, nouvelle paire chez le nouveau fournisseur, invalidation des grants et période de transition contrôlée. |
| Indisponibilité du signer | Impossible de signer les appels nouveaux. | HSM en cluster, service régional redondé, quotas, stratégie de reprise ; ne pas contourner en désactivant la vérification. |

### 8.1 Attaques à ne jamais accepter

- Signature acceptée lorsque DNSSEC est invalide ou non vérifié, sans politique explicite de dégradation.
- Endpoint de signature accessible uniquement avec un nom de domaine et aucune preuve de workload.
- Signature non liée à l’audience, au chemin ou au contenu de la requête.
- Nonce jamais mémorisé par le fournisseur d’API, permettant le rejeu.
- Clé privée RAVEN exportée vers le client, le fournisseur d’API ou un fichier de configuration.
- Réutilisation de la même clé privée RAVEN comme clé DNSSEC, clé TLS ou clé d’un autre domaine.

### 8.2 TLS reste obligatoire

Les signatures de message protègent l’intégrité et l’authenticité des composants couverts, mais elles ne chiffrent pas le corps et ne remplacent pas TLS. Le RFC 9421 rappelle explicitement que TLS reste nécessaire pour la confidentialité en transit et contribue à réduire les risques de rejeu [4]. Toutes les communications client–RAVEN et client–API doivent donc utiliser HTTPS avec une configuration TLS moderne.

## 9. Cycle de vie, révocation et continuité de service

### 9.1 États d’une identité RAVEN

| État | Signification | Comportement attendu |
|---|---|---|
| PENDING | Activation commencée, DNS non encore validé. | Aucune signature opérationnelle. |
| ACTIVE | Clé publiée et DNSSEC validé. | Signatures autorisées selon les grants. |
| ROTATING | Nouvelle clé publiée, période de chevauchement. | Ancienne et nouvelle clés acceptées selon politique et dates. |
| SUSPENDED | Suspension administrative ou suspicion de compromission. | Aucune nouvelle signature ; API refuse ou suspend l’accès. |
| REVOKED | Clé ou domaine explicitement révoqué. | Refus immédiat après propagation du statut et invalidation des caches. |
| EXPIRED | Domaine expiré ou relation contractuelle terminée. | Signer désactivé ; délégations et appels bloqués. |

### 9.2 Rotation de clé

21. Le fournisseur RAVEN génère une nouvelle paire dans le HSM et publie la nouvelle clé publique avec un nouveau kid.
22. Les fournisseurs d’API détectent et mettent en cache la nouvelle clé, tout en conservant temporairement l’ancienne selon les dates d’activation et de fin.
23. Le service de signature commence à signer avec la nouvelle clé ; les signatures créées avant la bascule restent vérifiables pendant une fenêtre limitée.
24. Une fois la période de chevauchement écoulée, l’ancienne clé est désactivée et son statut devient révoqué ou retiré.

### 9.3 Révocation d’urgence

Le fournisseur RAVEN doit pouvoir suspendre immédiatement la signature d’un domaine, d’un workload ou d’un grant. La révocation doit être propagée via un mécanisme de statut consultable par les fournisseurs d’API : endpoint de statut signé, liste de révocation ou autre mécanisme normalisé. Le DNS seul peut être insuffisant en raison des caches et des TTL. Un fournisseur d’API ne doit pas continuer à accepter indéfiniment une clé retirée de la zone.

### 9.4 Transfert de domaine entre fournisseurs

Un transfert de registrar est un changement d’autorité opérationnelle. Le fournisseur sortant doit cesser de signer au nom du domaine et révoquer ses grants selon une procédure de transfert. Le nouveau fournisseur génère une nouvelle clé RAVEN, publie la nouvelle clé publique et fait approuver ou rétablir les délégations. La continuité doit être conçue sans permettre à l’ancien fournisseur de conserver une capacité de signature après le transfert effectif.

### 9.5 Perte de clé ou panne HSM

Si la clé privée est perdue ou le HSM indisponible, le fournisseur RAVEN doit suspendre les signatures plutôt que dégrader la sécurité. La reprise peut s’appuyer sur une redondance HSM et des sauvegardes de clés chiffrées sous contrôle strict. Si la clé est compromise, il faut la révoquer et en générer une nouvelle ; la sauvegarde d’une clé suspecte ne doit pas être restaurée comme si de rien n’était.

## 10. Confidentialité, gouvernance et responsabilités

### 10.1 Minimisation des données

Les fournisseurs d’API ont besoin du domaine, du key ID, de l’empreinte de clé, du grant, des scopes et des traces nécessaires à la sécurité. Ils ne devraient pas recevoir les données d’authentification du compte registrar ni les détails internes du HSM. Le fournisseur RAVEN devrait limiter les journaux au domaine, au workload, à l’audience, au grant, au résultat et aux métadonnées utiles de l’opération, sans stocker inutilement les corps de requêtes.

### 10.2 Traçabilité

Les événements critiques doivent être journalisés de manière horodatée et protégée contre l’altération : génération de clé, publication DNS, changement de grant, demande de signature, refus, rotation, révocation, transfert et accès opérateur. Les journaux doivent permettre une enquête sans conserver des données personnelles ou métier excessives.

### 10.3 Responsabilités

| Partie | Responsabilités minimales |
|---|---|
| Titulaire du domaine | Sécuriser le compte de domaine, approuver les intégrations, protéger les identités de workloads et maintenir les domaines à jour. |
| Fournisseur RAVEN | Garder la clé privée, sécuriser le HSM et le signataire, appliquer les grants, fournir disponibilité, révocation, journaux et réponse incident. |
| Fournisseur d’API | Valider DNSSEC et signatures, vérifier les nonces, appliquer les scopes et quotas, ne jamais contourner un échec de vérification. |
| Opérateur DNS | Maintenir la disponibilité et l’intégrité DNSSEC, gérer les publications et les changements de zone conformément aux délégations. |
| Écosystème / gouvernance | Maintenir les profils, les algorithmes, le registre des extensions et un processus de divulgation coordonnée des vulnérabilités. |

### 10.4 Transparence du fournisseur de domaine

Le fournisseur RAVEN concentre un pouvoir sensible : il peut signer au nom des domaines qu’il héberge. Les engagements contractuels devraient préciser la non-exportation des clés, les contrôles internes, les régions de traitement, les sous-traitants, les délais de notification, les modalités d’audit, la procédure d’urgence et les conditions de sortie/transfert. Un mécanisme de transparence des clés et des événements de rotation peut être étudié pour détecter les substitutions abusives.

## 11. Déploiement progressif et critères de conformité

### 11.1 Phase 0 - spécification

- Définir la terminologie normative : RAVEN Provider, Domain Identity Key, Grant, Workload, Audience, Signer.
- Fixer les formats DNS initiaux, le profil RFC 9421, les algorithmes, les temps de vie et le mécanisme de statut/révocation.
- Écrire le modèle de menace, les invariants de sécurité et les exigences minimales HSM.
- Faire examiner le protocole par des cryptographes, des spécialistes DNS, des opérateurs API et des équipes d’exploitation.

### 11.2 Phase 1 - prototype fermé

- Implémenter un fournisseur RAVEN de test avec HSM ou HSM de développement isolé.
- Créer un agent client minimal et un SDK de signature distante.
- Intégrer un fournisseur d’API pilote, par exemple un service de test d’envoi d’e-mails.
- Tester DNSSEC, DNS cache, nonce, horodatage, replay, rotation, révocation et indisponibilité du signataire.

### 11.3 Phase 2 - pilote interopérable

- Tester avec plusieurs registrars/DNS providers et plusieurs fournisseurs d’API indépendants.
- Publier un profil d’interopérabilité et des vecteurs de test cryptographiques.
- Faire effectuer un audit de sécurité indépendant et un test d’intrusion externe.
- Mesurer la latence ajoutée par la signature distante, les taux d’échec et les coûts HSM.

### 11.4 Phase 3 - standardisation et production

- Publier une spécification publique et soumettre les extensions nécessaires aux organismes compétents (IETF/IANA selon le périmètre).
- Créer un programme de conformité avec tests positifs et négatifs.
- Mettre en place une politique de sécurité, un programme de divulgation des vulnérabilités et une gouvernance des versions.
- Déployer progressivement, en gardant les systèmes API existants comme voie de secours contrôlée pendant la migration.

### 11.5 Critères minimaux d’acceptation

| Domaine de test | Critère de réussite |
|---|---|
| Garde de clé | La clé privée n’est jamais exportée du HSM et aucune API utilisateur ne permet de la lire. |
| DNS | La clé publique est publiée, validée par DNSSEC et les échecs de validation sont refusés. |
| Signature | Une modification de méthode, d’hôte, de chemin ou de contenu invalide la signature. |
| Anti-rejeu | Une requête capturée ne peut pas être acceptée deux fois. |
| Audience et scope | Une signature pour un service ou scope ne fonctionne pas sur un autre. |
| Workload | Un processus non autorisé ne peut pas demander des signatures, même s’il connaît le domaine. |
| Révocation | Une clé, un grant ou un workload révoqué est refusé dans le délai de propagation annoncé. |
| Panne | L’indisponibilité DNSSEC/HSM ne désactive jamais silencieusement les contrôles de signature. |

## 12. Limites ouvertes et décisions à prendre

RAVEN est une architecture proposée. Avant de prétendre à une interopérabilité universelle, plusieurs décisions doivent être prises et validées par des implémentations indépendantes.

**Qui est le fournisseur RAVEN ?** Le registrar, l’hébergeur DNS ou un service spécialisé délégué ? Il faut un mécanisme de découverte fiable et une responsabilité contractuelle claire.

**Quel format DNS ?** Un TXT dédié est simple pour le prototype. Un type RR dédié serait plus propre à long terme, mais exige une spécification et une procédure de standardisation.

**Comment authentifier les workloads ?** SPIFFE, OIDC fédéré, certificat machine ou autre mécanisme. Le protocole doit couvrir les environnements cloud, Kubernetes, VPS et serveurs physiques.

**Signature en ligne ou jeton court ?** La signature par requête offre un lien fort au message mais augmente la latence et la dépendance au signer. Des assertions de courte durée peuvent réduire la latence, mais doivent être liées à une preuve de possession et un scope.

**Comment diffuser la révocation ?** DNS TTL seul, endpoint de statut signé, liste de révocation, transparence ou combinaison ? Cette décision est centrale pour la sécurité.

**Quelle granularité d’identité ?** Un domaine complet, un sous-domaine, un tenant ou une identité de service distincte ? Le risque de partage d’identité entre applications doit être étudié.

**Quel niveau d’assurance HSM ?** Définir les niveaux requis selon le secteur, la juridiction, le volume de domaines et les conséquences d’une compromission.

**Que signifie « sans clé API » ?** La promesse doit être formulée comme « sans clé API statique propre à chaque fournisseur ». Le bootstrap de workload reste une preuve d’identité à gérer, idéalement automatiquement.

> **Position recommandée pour la version 0.1**
>
> Commencer par un profil fermé et explicite : un fournisseur RAVEN, un service d’API pilote, une clé par domaine conservée dans un HSM, un enregistrement TXT signé DNSSEC, des signatures HTTP conformes au RFC 9421 et une authentification de workload fédérée. Ne pas chercher la généralisation avant d’avoir prouvé le modèle de sécurité de bout en bout.

---

## Annexe A - Exemple de données et de politique

### A.1 Métadonnées de domaine chez un fournisseur d’API

*Objet illustratif - les noms de champs ne sont pas normatifs*

```json
{
 "domain": "exemple.com",
 "raven_version": "1",
 "key_id": "2026-01",
 "public_key_fingerprint": "sha256:<empreinte>",
 "dnssec_status": "secure",
 "grant_id": "grant_7f31...",
 "audience": "api.mailprovider.example",
 "scopes": ["mail.send"],
 "grant_status": "active",
 "grant_expires_at": "2027-01-18T00:00:00Z"
}
```

### A.2 Politique de signature côté fournisseur RAVEN

*Exemple illustratif - politique locale*

```
domain = exemple.com
workload = spiffe://client.example/prod/mailer
audience = api.mailprovider.example
grant = grant_7f31...
allowed = POST /v1/messages
scope = mail.send
max_body = 1 MiB
max_rate = policy-defined
expires = now + short-window
nonce = unique, single-use
```

## Annexe B - Glossaire

| Terme | Définition concise |
|---|---|
| API key | Secret statique ou jeton utilisé par une API pour identifier un client ; souvent propre à un fournisseur. |
| Audience | Service destinataire pour lequel une signature ou un jeton est valable. |
| DNSSEC | Extensions de sécurité DNS permettant de valider l’origine et l’intégrité des données DNS. |
| Grant | Délégation explicite et limitée accordée à un service ou workload. |
| HSM | Hardware Security Module : module matériel destiné à protéger et utiliser des clés cryptographiques. |
| Nonce | Valeur unique utilisée une fois pour empêcher le rejeu d’une preuve. |
| RAVEN signer | Service distant qui autorise et réalise la signature au moyen de la clé privée gardée par le fournisseur RAVEN. |
| Workload identity | Identité cryptographique ou fédérée d’un processus, conteneur, serveur ou service logiciel. |

## Annexe C - Références techniques

[1] RFC 9364 - DNS Security Extensions (DNSSEC), Best Current Practice, février 2023. Consulter

[2] RFC 4034 - Resource Records for the DNS Security Extensions, mars 2005. Voir notamment les contraintes du type DNSKEY. Consulter

[3] RFC 8555 - Automatic Certificate Management Environment (ACME), mars 2019. Le challenge DNS-01 illustre la validation d’un contrôle de domaine via TXT, sans constituer le protocole RAVEN. Consulter

[4] RFC 9421 - HTTP Message Signatures, février 2024. Base proposée pour signer les composants d’une requête HTTP. Consulter

[5] RFC 9530 - Digest Fields, février 2024. Définit notamment Content-Digest pour le contenu HTTP. Consulter

[6] SPIFFE - The SPIFFE Standard et concepts de workload identity, documentation officielle. Consulter

[7] NIST SP 800-57 Part 1 Rev. 5 - Recommendation for Key Management: General, mai 2020. Consulter

[8] RFC 8693 - OAuth 2.0 Token Exchange, janvier 2020. Référence utile pour les échanges de jetons à audience et scope limités. Consulter

*Les standards cités sont des briques de référence. Leur présence dans ce livre blanc ne signifie pas qu’ils définissent RAVEN ni qu’ils valident à eux seuls cette architecture.*

## Conclusion

RAVEN propose de déplacer la garde de la clé privée hors des applications clientes et des fournisseurs d’API, vers le fournisseur de domaine, qui agit comme autorité cryptographique de signature. Le domaine devient une identité réutilisable ; la clé publique est publiée et authentifiée par DNSSEC ; le fournisseur d’API vérifie chaque preuve et conserve la décision d’autorisation.

La clé privée conservée chez le fournisseur de domaine est à la fois la caractéristique distinctive de RAVEN et sa responsabilité majeure. Elle impose un service de signature distant strictement contrôlé, une identité de workload, des délégations précises, une protection HSM, une révocation rapide et des audits indépendants. Avec ces garde-fous, RAVEN peut viser la disparition des clés API statiques propres à chaque service, sans faire disparaître les garanties d’authentification et d’autorisation indispensables à la sécurité.
