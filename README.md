# She Can Foundation — Website Prototype

A single-page foundation website presenting its mission, programs, impact, volunteer opportunities, and newsletter interface. It includes responsive navigation, theme switching, animated sections, and custom information modals.

## Run locally

Serve this repository with a static HTTP server. For example, with Python 3 installed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/index.html`. No package installation or build step is required.

## Source and behavior

`index.html` contains the HTML, embedded CSS, and JavaScript. There are no package dependencies to install and no backend or database configuration. The selected theme is persisted in localStorage under `she-can-theme`; external fonts, icons, and images require network access.

## Form limitations

The volunteer and newsletter handlers prevent normal submission, display a success modal, and reset the fields. They do **not** send an API request, save a registration, subscribe an address, or send an email. The confirmation copy is demonstration UI, not proof of a completed registration.

Connect a real backend or form service before collecting submissions. Organization statistics and impact statements are page content and are not independently validated by the implementation.

## Development

Edit sections, styles, and handlers in `index.html`. Check navigation, both themes, modal close behavior, form validation, and responsive layout after changes. There is no automated test suite or build step.
