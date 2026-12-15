# ArchFlow

Design cloud architectures in your browser. Connect services on a canvas, group them into networks, and compare estimated monthly costs as you change the design.

**[Open ArchFlow](https://markkatsdesign.github.io/archflow/)** · [Example design](docs/architecture-1768735131289.json) · [SaaS walkthrough](docs/saas-architecture-guide.md)

## Try an example

1. Download the example JSON above. In ArchFlow, choose **Skip and Start from Scratch** if the wizard appears.
2. Select **Import → Import JSON** and choose the file. Click a service to inspect it, or drag another service from the sidebar and connect it to the diagram.
3. Choose **Export → JSON** before closing the tab to save an editable copy. Importing a file replaces the current design.

To start your own design, use the wizard to choose a template based on your workload and budget, or start with an empty canvas.

## Share your design

- **PNG, PDF or Markdown**: export a diagram, a report or documentation.
- **Terraform**: generate starter files for supported AWS, Azure and Google Cloud services. ArchFlow does not deploy resources. Review the configuration and check provider pricing before use.

## Run locally

With Node.js 24 and npm, run these commands from the repository root:

```sh
npm ci
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173/archflow/`). Run `npm run build` to type-check and build the site, then `npm run preview` to serve the build locally.

## License

[Business Source License 1.1](LICENSE), including an Additional Use Grant for Microsoft Corporation.
