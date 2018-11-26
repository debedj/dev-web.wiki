
KUBERNETES

1-	PRESENTATION

Kubernetes (communément appelé « K8s») est un système open source (créé en 2015 par Joe Beda, Brendan Burns et Craig McLuckie, rapidement rejoints par d'autres ingénieurs de Google comme Brian Grant et Tim Hockin) permettant d'automatiser le déploiement, la montée en charge et la gestion des applications conteneurisées, conçu à l'origine par Google et offert à la Cloud Native Computing Foundation. Il vise à fournir une « plate-forme permettant d'automatiser le déploiement, la montée en charge et la mise en œuvre de conteneurs d'applications sur des clusters de serveurs ». Il fonctionne avec toute une série de technologies de containers, et est souvent utilisé avec Docker.
Kubernetes comprend des composants essentiels qui sont :
•	Maître : Exécute l'interface de programmation d'application (API, Application Programming Interface) de Kubernetes, et contrôle le cluster.
•	Label : Il s'agit d'une paire clé/valeur utilisée pour la découverte de services. Un label marque les conteneurs et les fédère au sein de groupes.
•	Contrôleur de réplication : Il garantit que les nombres de pods demandés s'exécutent selon les exigences de l'utilisateur. Ce composant gère l'évolution horizontale des conteneurs, en régulant leur nombre pour répondre aux besoins de traitement de l'application en général.
•	Service : Intégrateur et équilibreur de charge configuré automatiquement qui s'exécute à l'échelle du cluster.


2-	AVANTAGES 

Le principal avantage de la technologie Kubernetes est qu'elle offre une plateforme dédiée à la planification et à l'exécution de conteneurs sur des clusters de machines physiques ou virtuelles. Autrement dit, elle aide à mettre en œuvre et à utiliser une infrastructure de conteneurs dans les environnements de production. Kubernetes vise avant tout l'automatisation des tâches opérationnelles, c'est pourquoi cette technologie permet d'effectuer un grand nombre des tâches que d'autres plateformes d'applications et systèmes de gestion permettent déjà de faire. 
Avec Kubernetes, nous pouvons :
•	orchestrer des conteneurs sur plusieurs hôtes ;
•	optimiser l'utilisation de matériel afin de maximiser les ressources requises pour l'exécution des applications d'entreprise.
•	contrôler et automatiser les déploiements et mises à jour d'applications.
•	monter et ajouter des systèmes de stockage pour exécuter des applications avec état.
•	mettre à l'échelle des applications conteneurisées et leurs ressources à la volée.
•	gérer des services de façon déclarative et garantir ainsi que les applications déployées s'exécutent toujours de la manière dont ils ont été déployés.
•	vérifier l'intégrité des applications et les réparer automatiquement grâce au placement, au démarrage, à la réplication et à la mise à l'échelle automatique.


3-	INCONVENIENTS

L’un des défauts souvent reproché à Kubernetes est en effet sa complexité. Par exemple, Kubernetes est très long à installer et à configurer, et nécessite une certaine planification car les nœuds doivent être définis avant de débuter. La procédure diffère également pour chaque système d’exploitation.

	Problème des dépendances
Les VM classiques sont extrêmement autonomes, chacune comprenant un système d'exploitation (OS) unique, des pilotes et des composants d'application. Elles peuvent également migrer vers n'importe quel autre système du moment qu'un hyperviseur approprié est disponible.
De leur côté, les conteneurs s'exécutent sur un OS et partagent la majeure partie du noyau sous-jacent ainsi qu'un grand nombre de fichiers binaires et de bibliothèques. D'après Bittman, les dépendances imposées aux conteneurs peuvent limiter la portabilité entre serveurs.
Par exemple, les conteneurs Linux sous Kubernetes ne peuvent pas être exécutés sur les versions actuelles de Windows Server.
La réponse est plus un constat qu'une véritable solution : les conteneurs peuvent être créés et multipliés en quelques secondes, tandis que les systèmes d'exploitation évoluent pour créer des variantes « micro » ou « nano » capables d'offrir une formidable stabilité et des redémarrages extrêmement rapides.
Au niveau natif, les conteneurs sont plus disponibles dans ces environnements et il est toujours possible de les déplacer ou d'en supprimer tant que d'autres serveurs sont disponible dans le datacenter.
Ces dépendances s'allègent au fur et à mesure que de nouveaux OS apparaissent. Ainsi, Windows Server 2016 prévoit la prise en charge de Kubernetes et des conteneurs Hyper-V natifs. Par ailleurs, outre Kubernetes, de nombreuses plateformes de conteneurs sont disponibles : LXC, Parallels Virtuozzo, Joyent, Canonical LXD, Spoon et d'autres encore. Même VMware entre dans la course.
	Faiblesse relative de l'isolement
Les VM reposant sur un hyperviseur offrent un degré élevé d'isolement les unes des autres, car les ressources matérielles du système sont toutes virtualisées et présentées aux VM par le biais de l'hyperviseur.
Autrement dit, une bogue, un virus ou une intrusion peut porter atteinte à une VM sans se propager aux autres.
Les conteneurs, eux, sont plus vulnérables, car ils partagent un noyau et des composants systèmes et leur fonctionnement exige déjà un niveau d'autorisation élevé (généralement l'accès root dans les environnements Linux).
En conséquence, les erreurs et attaques ont bien plus de chances de se répercuter sur un OS sous-jacent et sur d'autres conteneurs, risquant ainsi de propager des activités malveillantes bien au-delà de l'événement d'origine.
Certes, les plateformes de conteneurs évoluent dans le sens d'une séparation des droits des OS et d'une restriction des comportements contraires à la sécurité. Mais, comme l'explique Thomas Bittman, les administrateurs peuvent d'ores et déjà renforcer la sécurité en exécutant les conteneurs dans une VM. Par exemple, il est possible de configurer une VM Linux sur Hyper-V et d'y installer des conteneurs Kubernetes.
Dans cette configuration, même en cas d'atteinte aux conteneurs, la faille ne s'étendra pas en dehors de la VM, limitant ainsi la portée des dégâts potentiels.

