![Mustapha Mountassir · Étudiant ingénieur en génie logiciel à l’INPT de Rabat](assets/profile-banner.svg)

[LinkedIn](https://www.linkedin.com/in/mustapha-mountassir-baa40838a/) · [Me contacter par e-mail](mailto:mountassir.mustapha@ine.inpt.ac.ma)

**Que peut encore faire une application quand on passe en mode avion ?** C’est une question qui relie plusieurs de mes projets. Sur Android, j’ai travaillé sur deux usages très différents : chercher un mot et réviser un passage du Coran. Dans les deux cas, une décision technique change l’expérience dès la première ouverture : quelles données embarquer avec l’application ?

### Deux applications à essayer hors ligne

**[WordBridge](https://github.com/Mount1ssir/translator-)** · `Kotlin` `Android` `ML Kit`  
Installez l’APK, activez le mode avion, puis cherchez un mot anglais. Le dictionnaire embarqué contient plus d’un million d’entrées et fonctionne dès le premier lancement. Pour la traduction entre français, anglais et arabe, l’application gère séparément les modèles de langue. [Télécharger la version Android](https://github.com/Mount1ssir/translator-/releases/tag/v1.0.5) · [Explorer le dictionnaire Kotlin](https://github.com/Mount1ssir/translator-/blob/main/app/src/main/java/org/localtranslator/Dictionary.kt)

**[Hifz · حفظ](https://github.com/Mount1ssir/Hifz-open-source)** · `Flutter` `Dart`  
Choisissez un passage du Coran et essayez de le restituer mot par mot. L’édition publique prépare les 604 pages à partir des sources Tanzil lors de la construction de l’application. Le lecteur et les exercices de mémorisation peuvent ensuite utiliser ces données sur le téléphone. [Voir comment les pages sont préparées](https://github.com/Mount1ssir/Hifz-open-source/blob/main/tool/import_quran.py)

### Du geste de l’utilisateur au code

| Projet | Un parcours à suivre |
| --- | --- |
| **[BarkahFlow](https://github.com/Mount1ssir/barkahflow)** · Caisse et stock | Un commerçant ajoute un produit au panier et encaisse la vente. Suivez le parcours du [panier](https://github.com/Mount1ssir/barkahflow/tree/main/components/pos) jusqu’aux [tables SQLite](https://github.com/Mount1ssir/barkahflow/blob/main/src/lib/db.ts). |
| **[Travelo](https://github.com/Mount1ssir/k8s-travelo)** · Réservation de vols | Comment la même adresse peut-elle servir l’interface React et l’API Spring Boot ? Les deux règles du [manifeste Ingress](https://github.com/Mount1ssir/k8s-travelo/blob/main/k8s/ingress.yaml) montrent où Kubernetes envoie chaque requête. |
| **[ComptaCloud](https://github.com/Mount1ssir/ComptaCloud)** · Portail de cabinet comptable | Un cabinet invite un collaborateur à consulter ses dossiers clients. Les [migrations PostgreSQL](https://github.com/Mount1ssir/ComptaCloud/tree/main/supabase/migrations) permettent de suivre la construction des droits et de l’isolation entre cabinets. |
| **[Bankify](https://github.com/Mount1ssir/Bankify---Application-Web-de-Gestion-des-D-penses)** · Finances personnelles | Une dépense saisie dans le navigateur rejoint le tableau de bord. Les [routes Express](https://github.com/Mount1ssir/Bankify---Application-Web-de-Gestion-des-D-penses/tree/main/backend/routes) relient la saisie aux données conservées dans MongoDB. |

### Ma boîte à outils

| Domaine | Technologies utilisées dans mes projets |
| --- | --- |
| Web et API | TypeScript, JavaScript, HTML/CSS, React, Next.js, Node.js, Express, Java, Spring Boot |
| Mobile | Kotlin, Flutter, Dart, React Native, Expo, Capacitor |
| Données | SQLite, PostgreSQL, Supabase, MySQL, MongoDB |
| Développement et déploiement | Python, Git, Linux, Docker, Kubernetes, Figma |

### Formation

**Cycle ingénieur ASEDS · INPT, Rabat** — *Advanced Software Engineering for Digital Services*, en cours.  
En **INE1**, le programme couvre l’algorithmique, la programmation orientée objet, Linux, les réseaux et les bases de données. En **INE2**, ces bases servent à concevoir et tester des API, à étudier les systèmes distribués et la sécurité applicative, et à aborder le cloud, le DevOps et le machine learning.

**CPGE TSI** · Lycée Reda Slaoui, Agadir (2023–2025)  
**Bac STE** · Lycée Ibn Soulayman Rasmouki, Tiznit (2023)
