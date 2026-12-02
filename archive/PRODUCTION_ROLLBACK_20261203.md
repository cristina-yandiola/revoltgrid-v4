# Production rollback record — v4 go-live 03.12.2026

Before v4 went live on revoltgrid.de (Netlify site a8271d90-5ef9-4f1d-80bb-3ce2fdabb642),
the live production deploy was:

- **Deploy ID: 6b0327f20a9b1a6beb60828c** (published 2026-11-22, v3 site, source repo ~/revoltgrid-v3)

To restore the previous (v3) website:
    npx netlify-cli api restoreSiteDeploy --data '{"site_id":"a8271d90-5ef9-4f1d-80bb-3ce2fdabb642","deploy_id":"6b0327f20a9b1a6beb60828c"}'

v3 source remains intact in ~/revoltgrid-v3 (GitHub cristina-yandiola/revoltgrid-v3).
