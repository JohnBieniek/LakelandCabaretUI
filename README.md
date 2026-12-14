# Lakeland Cabaret UI

A responsive Angular 22 website for Lakeland Cabaret, a Mid-Michigan entertainment collective offering music and DJ services, fire shows, and flow performances for weddings, parties, festivals, and community celebrations.

## Client content editor

Pages CMS provides controlled browser forms for business details, page copy, services, prices, photos, staff, testimonials, FAQs, announcements, and SEO. Content is stored in `src/content` and images in `public/images`. Clients can update content; Whimsy handles design, layout, and functionality.

See [CMS-GUIDE.md](CMS-GUIDE.md) for account setup, publishing, daily editing, and recovery instructions. The CMS files must be pushed to GitHub and the owner must connect Pages CMS before the hosted editor can be used.

## Development

The project pins Node.js 22.22.3 through `.node-version` and `.nvmrc`, which satisfies Angular 22.1 and is automatically detected by common deployment platforms and version managers. After installing dependencies, run:

```bash
npm start
```

Create a production build with:

```bash
npm run build
```

The production build is prerendered to `dist/cloudflare`, matching the Cloudflare Pages output directory.

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 22.1.2.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
