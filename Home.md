# Welcome to the **Keyfactor Actions** wiki!
---

The build process for our integrations is always evolving. This wiki will serve to document ongoing changes and upcoming intiatives to the build process, tools, and scripts as they relate to GitHub build automation

---

## [Abstracted Readme.md file generation](../wiki/Readme.md-file-generation)

The Readme.md file is now being generated using multiple templates. The templates used are dependent on the type of integration being built. The process is designed to be backward compatible so that older project that do not use the new template structure will still build correctly

## Updates to the integration-manifest

The integration-manifest.json contains new properties that are specific to each of the integration types that use the new templates. (PAM and Orchestrator)

## Using the integration-template repository

A (private) Keyfactor repository is being developed to make it easier to start creating new integration projects