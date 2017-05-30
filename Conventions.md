* This page collects best practice conventions for creating UI5Lab projects

## Tooling

* UI5Lab projects are published on public registries like npm or bower to be easily consumed in app projects

## Naming

* A UI5Lab project should have a unique namespace separated with "." for UI5 and "-" for npm
  * e.g. ui5 namespace "ui5lab.browser" and npm package "ui5lab-browser"

>TODO: document additional naming conventions, discussions pending

## Project Structure

* A starting point for UI5Lab projects can be the OpenUI5 recommendation for library projects: https://github.com/SAP/openui5/blob/master/docs/controllibraries.md

* Additional metadata and configuration files are needed to lookup and consume the project via the UI5Lab homepage and npm

>TODO: document metadata once finalized