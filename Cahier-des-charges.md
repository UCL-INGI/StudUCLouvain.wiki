# Spécifications fonctionnelles
Cette section va décrire les spécifications fonctionnelles attendues de l'application. Celles-ci résultent de l'analyse du contexte et des besoins, énoncés précédemment, auxquels elle doit répondre. Les spécifications fonctionnelles vont décrire le comportement attendu de l'application en terme d'activités.

## Front-end
Cette section se concentre exclusivement sur les fonctionnalités attendues de l'interface entre les utilisateurs et l'application.

### Structure de l'information
L'arborescence des pages n'est pas profonde, afin que l'utilisateur ne se perde pas dans un dédale sans fin de pages pour trouver l'information qu'il désire. Pour ce faire l'application est limitée à une profondeur de deux pages. Depuis toutes les pages racines se trouvant au deuxième étage de l'arbre, il est possible d'accéder directement aux autres pages racines se trouvant au même niveau, à l'aide du menu de navigation. Pour les pages enfants des pages racines, le bouton retour en arrière les ramène à la page parent précédente. Avec une telle structure horizontale, il est important de bien catégoriser les fonctionnalités afin qu'il n'y en ait pas trop en vu de minimiser le nombre pages racines, différentes pour que l'utilisateur se retrouve facilement dans la structure.

### Description des fonctionnalités par écran

- [Home] La page Home sert de page d'acceuil de l'application, elle permet d'accéder rapidement aux différentes fonctionnalités.
- [News] Contient plusieurs onglets reprennant des actualités liées à l'université. L'utilisateur peut également chosir sa faculté afin de suivre les nouvelles qui lui sont liées et également d'accéder aux valves à l'aide d'un lien.
- [Détails news] Affiche l'ensemble détaillé des informations pour une nouvelle particulière.
- [Événements] Affiche une liste des événements en cours ou à venir sur le campus. Cette liste peut être filtrée selon différents paramètres : le type d'activité, l'écart de temps avec l'événement à venir. L'événement peut également être ajouté à son agenda ou à ses événements favoris.
- [Détails événement] Affiche de plus amples informations sur l'événement sélectionné. Les actions possibles sont les même que pour la liste des événements. Une action supplémentaire est d'être dirigé directement sur la page de l'événement. 
- [Sports] Affiche une liste des activités sportives en cours ou à venir  sur le campus et une liste reprenant les entraînements universitaires. Cette liste peut être filtrée selon le type de sport. On peut ajouter une séance de sport à son agenda de manière ponctuelle. Une séance de sport peut être ajoutée comme favori.
- [Détails sport] En sélectionnant dans la liste une séance de sport, l'utilisateur peut accéder aux informations détaillées de celle-ci.
- [Services Desk] Affiche les informations utiles concernant la connexion au réseau edurom, et d'autres informations utiles aux étudiants nouvellement arrivés ainsi que d'un accès au répertoire.
- [Détails employé] En sélectionnant dans la liste un employé, l'utilisateur peut accéder aux informations détaillées de celui-ci.
- [Restaurants] Lance l'application des restaurants universitaires Resto4u si celle-ci est déjà installée sur le smartphone. Si ce n'est pas le cas, l'application lance le store pour proposer de l'installer. Lorsque l'utilisateur a fini avec l'application Resto4u, il revient sur la page "restaurants" qui affiche des informations pratiques sur ceux-ci.
- [Configuration] Page permettant à l'utilisateur de choisir la langue d'affichage et son campus. 
- [Carte interactive] Affiche une carte Google map avec une liste des différents points d'intérêt tels que les parkings, les bibliothèques, les auditoires, .... Les points d'intérêt sont également affichés sur la carte à l'aide de marqueur. L'utilisateur peut afficher l'itinéraire jusqu'au point d'intérêt sélectionné en cliquant sur ce point et sur le bouton en bas à droite de la carte.
- [Mobilité] Reprend un ensemble d'applications liées à la mobilité (Commuty, SNCB, NextRide). Le fonctionnement est le même que pour les resto universitaires, si l'application est installée celle-ci démarre sinon l'utilisateur est redirigé vers le store.
- [Connexion] Cette page permettra à l'utilisateur, faisant partie de la communauté UCL, de se connecter et d'accéder aux cours auxquels il est inscrit.
- [Études] Affiche la liste des cours auxquels l'utilisateur est inscrit. La liste serait pré-remplie à l'aide des information connues sur le bureau virtuel de l'étudiant. L'utilisateur peut également ajouter des cours selon ses désirs. Sur cette page, l'utilisateur a également accès au lien vers les sites Internet officiels de l'université (moodle et portail UCL).
- [Horaire] Pour un cours sélectionné cette page affiche l'horaire des cours magistraux, des T.P. et des examens. Des détails tels que le professeur, l'auditoire, les étudiants acceptés, les heures, etc sont également affichés. Les séances de cours peuvent être ajoutées individuellement ou de manière groupée à l'agenda natif de l'appareil. 
- [Guindaille2.0] Affiche un ensemble d'informations relatives à la campagne Guindaille2.0 d'Univers santé.
- [Bibliothèques] Affiche une liste de l'ensemble des bibliothèques de l'UCL.
- [Détails bibliothèque] Affiche des détails de la bibliothèque sélectionnée comme son horaire durant l'année, son horaire durant les vacances, les jours de fermetures, etc.

