# Legacy Academic Portfolio — React

**Historical source snapshot:** [2024-12-31 (db97f99)](https://github.com/abdullahsoomro/abdullahsoomro.github.io/commit/db97f997d3b6c3c30f4cd29c52c347ca6f6099e1). This README is a retrospective description of that revision, not a claim that documentation or deployment existed on that date.

A historical Create React App portfolio prototype presenting academic interests, research projects, publications, courses and contact information.

## Application flow
- [src/App.js](src/App.js) defines the primary page sections, project/publication cards and contact form state.
- [src/index.js](src/index.js) is the React entry point; [src/App.css](src/App.css) contains component styles.
- [public/](public/) contains the browser shell and static assets.
- [GitHub Actions workflow](.github/workflows/jekyll-gh-pages.yml) is a Jekyll Pages workflow; it does not establish a verified React build/deployment.

## Local development
The project was bootstrapped with Create React App. In a compatible Node environment run `npm ci`, `npm start`, `npm test` or `npm run build`. The historical source imports local UI aliases/components and icons not fully supplied/configured in this checkout; a clean build is not confirmed. The contact handler is a stub, not a working backend.

## Engineering progression
This is a web prototype, not an ML experiment or a hosted prediction service. A later [Next.js portfolio](https://www.soomro.site) provides project case studies and browser-based demonstrations. Historical prototype content is not evidence of model deployment.
