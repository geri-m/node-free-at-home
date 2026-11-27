# free@home Addon Development - Context & Guidelines

This file provides foundational context and documentation links for working with the `@busch-jaeger/free-at-home` project. It serves as a reference for interacting with the ABB-free@home local device API.

## Project Overview
This project is a TypeScript library (`@busch-jaeger/free-at-home`) designed to interface with the ABB-free@home System Access Point (SAP). It provides OpenAPI clients (Addon, FHAPI, RPC, Serial) and utilities to create and control virtual devices via WebSockets and local REST APIs.

## Important Links & Documentation
*   **Addon Development Kit Documentation:** [ABB free@home Addons Preview](https://busch-jaeger.github.io/free-at-home-addon-development-kit-documentation-preview/)
    *   *Explains the architecture, packaging (Node.js archives in containers), and deployment of addons onto the SAP.*
*   **Project Wiki / General Docs:** [GitHub Wiki](https://github.com/Busch-Jaeger/node-free-at-home/wiki)
*   **NPM Package:** [@busch-jaeger/free-at-home](https://www.npmjs.com/package/@busch-jaeger/free-at-home)

## Local Environment Details
*   **Local System Access Point (SAP) IP:** `http://192.168.70.199`
*   **Swagger UI (Sysap Debug Console):** `http://192.168.70.199/swagger/fhapi`
*   **Local API Endpoint:** `http://192.168.70.199/fhapi/v1` *(Note: Requires authentication)*

## Codebase Context
*   **OpenAPI Specifications:** Located in the `specs/` directory (`fhapi.yaml`, `addon.yaml`, `rpc.yaml`, `serial.yaml`). These define the contracts for the API endpoints.
*   **Virtual Channels:** Located in `src/virtualChannels/`. These classes represent the different types of devices (e.g., switches, dimmers, thermostats) that can be emulated by the addon.
*   **Code Generation:** The project uses `openapi-typescript-codegen` (via `generate.js`) to generate TypeScript clients from the specifications in the `specs/` folder.

## Development Workflow Notes
1.  **Local API:** To interact with the SAP programmatically, the Local API must be enabled on the SAP device.
2.  **Addons:** Addons are packaged as Node.js applications and uploaded to the SAP. They run internally and communicate with the local-API.
3.  **Authentication:** Accessing the live API endpoints on the SAP requires valid credentials or tokens. When testing against the live SAP, ensure proper authentication is configured.
