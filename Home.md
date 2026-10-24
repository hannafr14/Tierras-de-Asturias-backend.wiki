# Backend Wiki

Technical documentation for the Tierras de Asturias API, based on the repository's code.

## Contents

- [README and Local Setup](https://github.com/hannafr14/Tierras-de-Asturias-backend/blob/dev/README.md)
- [API and Examples](https://github.com/hannafr14/Tierras-de-Asturias-backend/wiki/API)
- [Architecture and Data Model](https://github.com/hannafr14/Tierras-de-Asturias-backend/wiki/Architecture-and-Data)
- [Authentication and Security](https://github.com/hannafr14/Tierras-de-Asturias-backend/wiki/Security)
- [Operations, Testing, and Troubleshooting](https://github.com/hannafr14/Tierras-de-Asturias-backend/wiki/Operations-and-Testing)
- [Screenshots, Design, and Jira Links](https://github.com/hannafr14/Tierras-de-Asturias-backend/wiki/Media-and-Links)
- [Frontend Repository](https://github.com/hannafr14/Tierras-de-Asturias-Frontend)

## Responsibilities

The backend publishes the catalog, registers customers, maintains cookie-based authentication, and stores orders and their lines. Order history and details require a session and are restricted to the authenticated user.

The frontend manages interaction and visual state. The database stores the catalog, accounts, orders, and persistent remember-me tokens. The API does not store the cart.

## Delivery Scope

The existence of a route, DTO, or test does not imply a complete commercial workflow. This version does not include real payments, invoicing, stock updates, password recovery, or an administration panel.

This Wiki has a separate Git repository from the application. Local changes become visible here after they are committed and pushed to the Wiki's default branch. The application repository also contains documentation under `docs/wiki/`. Preparing or publishing documentation does not change Jira statuses. Supplied design and planning links are listed in [Project Links](https://github.com/hannafr14/Tierras-de-Asturias-backend/wiki/Media-and-Links).
