### Install sanity documents pane plugin

pnpm add sanity-plugin-documents-pane

### Sanity UI

pnpm install @sanity/ui

### inside the apps/web directory (next-sanity)

pnpm install next-sanity

next-sanity is a collection of utilities specifically tuned for Next.js when integrating with Sanity

@portabletext/react (installed as part of next-sanity) is a React Component for rendering Portable Text with default components and the option to extend them for your own block content.

### Install @sanity/image-url in Next.js project

pnpm add @sanity/image-url

### Extract the Studio schema

pnpm dlx sanity@latest schema extract

### Generate types

pnpm dlx sanity@latest typegen generate

### Automation of types generation

### in studio

Add these lines to package.json scripts:
"predev": "pnpm run typegen --enforce-required-fields",
"prebuild": "pnpm run typegen --enforce-required-fields",
"typegen": "sanity schema extract && sanity typegen generate --enforce-required-fields"

Then:
pnpm run typegen

### Create App SDK app

### in root day-one

pnpm dlx sanity@latest init --template app-sanity-ui --typescript --output-path apps/tickets

### Allow the url in studio's CORS

### in apps/studio

pnpm dlx sanity@latest cors add http://localhost:3334 --allow
