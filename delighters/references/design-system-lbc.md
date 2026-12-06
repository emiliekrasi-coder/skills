# Design system leboncoin (Spark)

Le skill s'appuie sur le design system Spark de leboncoin. Ne jamais inventer un token, un composant ou une valeur : les prendre dans les sources de vérité ou dans ce fichier.

## Sources de vérité, dans cet ordre

1. MCP Storybook : https://main--69d967830091f4360fd30d22.chromatic.com/?path=/docs/mcp--docs
2. Spark Android : https://github.com/leboncoin/spark-android
3. Spark iOS : https://github.com/leboncoin/spark-ios
4. Figma Spark Design System : https://www.figma.com/design/NsGfE3UnbhEyAPpVf3B60P/Spark-Design-System?node-id=1-2

En cas de conflit entre sources : suivre cet ordre, ne pas décider seul, escalader à l'équipe Spark.

Si la personne a accès à un fichier de référence Foundation à jour (tokens, typographie, espacements, motion), le lire en priorité. Sinon, ce fichier ne donne que les repères ci-dessous, qui peuvent être périmés.

## Règles à respecter

- Ne pas modifier ni supprimer un composant existant. Toute évolution passe par une demande sur le canal du design system (`#chan-ui`), à l'équipe visuelle ou à l'équipe Spark.
- Un nouveau composant ou un composant très custom sans équivalent Spark : demander un avis avant de l'intégrer. Dans un brief, le marquer "custom, à valider".
- **Rebranding en cours** : les tokens marqués "nouveau" (couleurs, typographie, iconographie, illustrations, Button, Icon Button, Chips, Data Input) ne doivent pas être utilisés en production sans confirmer le déploiement sur la plateforme visée. Dans le doute, escalader à l'équipe Spark.
- Un delighter respecte les thèmes (clair, sombre, contraste renforcé).

## Repères motion (confirmés sur le web, vérification du 2026-10-26)

Principes : rapide et efficace, attrayant, feedback.

| Animation | Durée |
|---|---|
| Scale / Rotate | 150 ms |
| Slide out / Fade | 250 ms |
| Slide in | 400 ms |
| Shake | 500 ms |
| Ping | 650 ms |

Durée par défaut : 250 ms. Sur iOS, les durées ne sont pas des tokens nommés.

Courbes : `ease-standard` (0.2, 0, 0, 1), `ease-decelerate` (0.05, 0.7, 0.1, 1), `ease-accelerate` (0.3, 0, 0.8, 0.15), `ease-linear`, et des variantes "back" avec dépassement.

Pour un delighter qui dépasse ces repères (animation longue de célébration, par exemple) : le dire, ne pas contourner. C'est une décision à valider avec l'équipe design system.

## Composants Spark utiles pour des delighters (disponibilité à vérifier par plateforme)

Statut : liste issue du fichier de référence interne daté du 2026-09-04, vérifiée en octobre 2026. Toujours revérifier sur Storybook, GitHub ou Figma avant de promettre un composant sur une plateforme.

- Snackbar / Toast, Badge, Tag, Chip, Card, Carousel (web seulement), Avatar, Dialog, Bottom Sheet (Android et iOS), Drawer, Progress Bar, Progress Tracker, Stepper, Rating, Switch, Icon, Button, Skeleton (web).
- Tous les composants ne sont pas présents sur toutes les plateformes. Si un composant manque sur iOS ou Android : le noter dans le brief.

## Identité

Thème grand public : Part (Nunito Sans sur web). Thème pro : Pro. Thème accessibilité : Contrast (AAA). Demander quel thème est visé avant de produire un brief.
