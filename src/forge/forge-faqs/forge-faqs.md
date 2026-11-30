---
guid: 1BB5FF22-B2F4-42C6-AEA8-3435053A5A2C
locale: en-us
app_type: traditional web apps, mobile apps, reactive web apps
platform-version: o11
figma:
summary: OutSystems 11 (O11) Forge projects include apps, integrations, libraries, and plugins, with guidance on licensing, sharing, support, and vulnerability coverage.
coverage-type:
  - remember
  - understand
topic:
  - forge-licensing-model
  - forge-overview
  - forge-project-types
  - forge-project-removal
audience:
  - Developer
  - Front-end developer
tags:
  - Forge
  - Libraries
  - Plugins
  - Security
  - Themes
  - UI
  - Widgets
outsystems-tools:
  - forge
isautopublish: true
---

# Forge FAQs

## What can I expect to find in the Forge? { #find-in-forge }

The [Forge](https://www.outsystems.com/forge/) is an OutSystems repository that lets community users share and collaborate on software projects. Software projects can be:

* Applications
* Integrations
* Device capabilities
* User Interface
* Functional libraries & utilities
* Development tools
* Demos & samples

The Forge is also the place where OutSystems Partners distribute their Business Solutions, which are pre-built solutions created by market specialists with industry expertise.

OutSystems also uses the Forge to distribute components that extend the platform’s capabilities. These components are separate from the platform release cycle, so OutSystems releases them to the community faster.

## What do you mean when you say "open-source projects"? { #open-source }

Individual contributors who share projects (that aren't Business Solutions) in the Forge follow a BSD licensing model, which imposes minimal restrictions on the use and distribution of covered software. A project’s code is provided as-is, and you can reuse and change it. This model promotes OutSystems Community collaboration.

Contributors can also share projects with other types of licenses, such as GPL. OutSystems doesn't monitor the licensing terms of projects that community members share in the Forge. You must verify the licensing model of each project you use and comply with its terms.

For more information about the BSD licensing model, refer to the [BSD 3-Clause License](http://opensource.org/licenses/BSD-3-Clause).

## Can I share my work in the Forge? { #share-work }

Yes. All members of the OutSystems Community can share their work. You can start your own project from scratch or join a team that's already working on an existing project.

The Community uses the Forge to accelerate development work and learn how to implement specific use cases. Test applications and code meant for a small, specific group of people don't fit this purpose, and OutSystems removes or rejects them.

## What kind of projects can I share or use? { #project-kind }

Software projects in Forge belong to one of the following categories:

### Applications

Fully working apps for different use cases that you can start using immediately or customize to fit your needs.

[Directory Mobile](https://www.outsystems.com/forge/component-overview/1397/directory-mobile) and [Order Management](https://www.outsystems.com/forge/component-overview/8878/order-management?) are examples of Applications.

### Integrations

Connections with systems external to OutSystems that enable additional functionalities on your apps.

### Device capabilities

Plugins that extend the features of your apps by allowing access to the capabilities of mobile devices.

[Camera Plugin](https://www.outsystems.com/forge/component/1390/camera-plugin) and [Key Store Plugin](https://www.outsystems.com/forge/component/1550/key-store-plugin) are examples of Device capabilities projects.

### User interface

Themes, layouts, patterns, and widgets that allow you to build great-looking apps in no time.

[OutSystems UI](https://www.outsystems.com/forge/component-overview/1385/outsystems-ui) and [Google Maps](https://www.outsystems.com/forge/component-overview/1396/google-maps-library) are examples of User interface projects.

### Functional libraries & utilities

Programming functions and utilities to develop and extend the end-user functionalities in your apps.

[JavaScript Utils](https://www.outsystems.com/forge/component/1392/javascript-utils) is an example of a Functional libraries & utilities project.

### Development tools

Components, frameworks, and libraries that support the developer in the app lifecycle management and CI/CD processes.

The [Case Management framework](https://www.outsystems.com/forge/component-overview/9179/case-management-framework) is an example of a Development tools project.

### Demos & samples

Guides and examples that demonstrate how specific tasks, capabilities, or how components work.

[OutSystems Maps Sample](https://www.outsystems.com/forge/component-overview/10984/outsystems-maps-sample) and [Data Grid Sample Reactive](https://www.outsystems.com/forge/component-overview/9765/data-grid-sample-reactive) are examples of Demos & samples projects.

## What level of curation, support, and vulnerability coverage can I expect from Forge projects? { #curation }

OutSystems develops, maintains, and supports OutSystems Supported projects. The community supports Trusted projects and projects that are neither supported nor trusted.

The [OutSystems vulnerability policy](https://success.outsystems.com/support/security/vulnerabilities/) covers OutSystems Supported projects only. For Trusted projects and projects that are neither supported nor trusted, run your own security scans. The scans confirm that these third-party, community-led projects meet your company's security requirements.

For more information about the curation levels and the support you can get for each project, refer to [Curating projects](curate-project.md).
