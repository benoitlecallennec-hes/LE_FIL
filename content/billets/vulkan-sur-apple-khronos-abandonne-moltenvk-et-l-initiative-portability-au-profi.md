---
uid: 01m8rhnwc5qm1zvx92v6v14bkn
title: "Vulkan sur Apple : Khronos abandonne MoltenVK et l'initiative Portability au profit de KosmicKrisp, désormais conforme Vulkan 1.4"
date: 2026-11-25T15:37:00.000Z
source: khronos.org
link: https://www.khronos.org/blog/from-portability-to-conformance-a-new-chapter-for-layered-vulkan-on-apple?utm_medium=social&amp;utm_source=newsfeed&amp;utm_campaign=MoltenVK_Deprecation&amp;utm_content=blog
tags:
  - 3d
lang: en
level: intermediate
format: article
reading_time: 7
image: https://www.khronos.org/images/jcogs_img/cache/a3561357-8cd0-4332-aa5d-30ebb514add7_-_28de80_-_ade52cc9e2371411e2f6a5e18fb8664a9767175d.png
summary: Le pilote KosmicKrisp de LunarG est désormais conforme à Vulkan 1.4 sur Apple silicon. Khronos retire donc l'initiative Vulkan Portability et l'extension provisoire `VK_KHR_portability_subset`, et déclare MoltenVK obsolète.
takeaways:
  - KosmicKrisp (LunarG, basé sur Mesa et NIR) est conforme Vulkan 1.4 sur Apple silicon et devient la voie recommandée sous macOS 26 et versions suivantes.
  - "Le SDK de la mi-décembre retire `VK_KHR_portability_subset` des en-têtes : le code qui l'utilise ne compilera plus."
  - Il faut toujours activer `VK_KHR_portability_enumeration` et `VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR` pour que le Loader énumère MoltenVK.
  - MoltenVK, désormais maintenu par la communauté, reste l'option pour les Mac Intel, les versions de macOS antérieures à macOS 26 et iOS.
status: rejected
draft: true
featured: false
---
Sur macOS et iOS, Vulkan passe par une implémentation « en couche » qui traduit ses appels vers Metal. MoltenVK a été la première à rendre ce chemin possible, mais ses choix de conception initiaux l'empêchaient d'atteindre la conformité complète. Il ne prend donc en charge qu'un sous-ensemble de Vulkan. L'initiative Portability a été créée pour encadrer ce cas. L'extension provisoire `VK_KHR_portability_subset` permet à un pilote de déclarer non pris en charge des fonctionnalités normalement obligatoires. L'extension `VK_KHR_portability_enumeration`, intégrée au Vulkan Loader, masque les périphériques non conformes tant que l'application ne les demande pas explicitement.

KosmicKrisp est un pilote Vulkan sur Metal développé par LunarG et financé par Google, qui s'en sert pour l'Android Emulator sur macOS. Il a passé la CTS Vulkan 1.3 en octobre 2025, puis la CTS Vulkan 1.4 en septembre 2026. Il s'appuie sur Honeykrisp, le pilote Mesa d'Alyssa Rosenzweig, et sur le framework Vulkan de Mesa, celui de RADV, ANV et NVK. Il a été intégré en amont dans Mesa 26.0. Ses shaders sont compilés par NIR, alors que MoltenVK passe par SPIRV-Cross vers le Metal Shading Language. GPU-Assisted Validation et Debug Printf fonctionnent avec KosmicKrisp, ce qui n'est pas le cas avec MoltenVK. LunarG indique que ses performances ont environ triplé depuis la conformité 1.3 et annonce la prise en charge de RenderDoc prochainement.

Le SDK prévu à la mi-décembre retirera `VK_KHR_portability_subset` de la spécification et des en-têtes Vulkan. Le code qui l'utilise ne compilera plus. `VK_KHR_portability_enumeration` est conservée comme fonctionnalité héritée : le Loader signalera les pilotes marqués `is_portability_driver` dans leur manifeste si l'application passe `VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR`. Les applications déjà livrées avec MoltenVK continuent de fonctionner. Pour recompiler, deux options : rester sur les en-têtes actuels, ou passer aux nouveaux en-têtes et supprimer l'usage de l'extension subset.

MoltenVK n'est plus maintenu par Khronos et passe à une maintenance communautaire au mieux. Il reste recommandé pour les Mac Intel, que KosmicKrisp ne prendra pas en charge, pour les Mac Apple silicon sous une version de macOS antérieure à macOS 26, et pour iOS. Sur Apple silicon avec macOS 26 ou plus récent, Khronos recommande KosmicKrisp, bâti sur Metal 4 et intégré au cœur du SDK Vulkan pour macOS depuis septembre 2026. LunarG espère le porter sur iOS.
