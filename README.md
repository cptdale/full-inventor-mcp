# MendLab3D CAD MCP

An MCP (Model Context Protocol) server that connects your AI app to the Autodesk Inventor session already open on your own Windows PC. It was previously called Full Inventor MCP.

- **AI apps:** Claude Code, Codex, the Claude desktop app, the ChatGPT desktop app, or another app that supports local MCP servers
- **Inventor:** your own licensed Autodesk Inventor 2025, 2026 or 2027. Inventor 2027 has the full set of tools. In 2025 and 2026 we tested the main jobs: parts, sheet metal, assemblies and drawing sets.
- **Windows:** Windows 10 or 11, x64
- **Coverage:** 576 Inventor tools across parts, assemblies, sheet metal and drawings
- **Read-back:** the AI can read the model or drawing back from Inventor to check a change. Review the result yourself before production use.

## Example

Ask for an A3 ISO drawing of a plate with front and top views. The AI creates the sheet from the Metric ISO template, places the views, then reads the drawing back to confirm the standard, units, sheet size and projection.

Walkthrough with screenshots: https://mendlab3d.co.nz/inventor-addons/inventor-mcp/walkthroughs/iso-a3-drawing-codex

## Get it

- Microsoft Store: https://apps.microsoft.com/detail/9MZ1Q6WMZK76?cid=github
- Product page: https://mendlab3d.co.nz/inventor-mcp
- First steps after setup: https://mendlab3d.co.nz/inventor-mcp/get-started

NZ$149 is the New Zealand price. Microsoft Store shows your local price in other countries.

## Your files

The server runs on your PC and does not upload your CAD models to MendLab3D. Results it reads from Inventor go to the AI app you choose to use. Details: https://mendlab3d.co.nz/inventor-mcp/privacy

## About this repository

This repository is a public information page. The software is sold through Microsoft Store, and its source code is not published here.

---

Developed in New Zealand by MendLab3D using AI coding tools. Independent product. Not affiliated with or endorsed by Autodesk. Autodesk and Inventor are trade marks of Autodesk, Inc.
