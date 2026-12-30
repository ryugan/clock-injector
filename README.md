# Clock injector

A Chrome extension prototype, built with React, to restyle a web page from a small popup.

> **Status:** unfinished prototype from 2019, kept as an archive. It uses Manifest V2, which current versions of Chrome no longer support, and its dependencies are out of date.

## The idea

Open the popup, pick a color, and the background of the page in the current tab changes.

## What is done

- A React popup with a list of eight colors. The selected color is previewed in the popup.
- A first script sent to the current tab with `chrome.tabs.executeScript`. For now it only logs the page address.
- Two standalone injection scripts: one changes the background color, the other adds a video below a login form, just for fun. Both return a result object with a code, some data and an error, and handle the case where the target element is missing.

## What is missing

- The popup is not connected to the injection scripts yet, so picking a color doesn't change the page.
- A move to Manifest V3, with `chrome.scripting.executeScript` and narrower permissions.
- An update of the dependencies.

## Tech stack

- React 16, ejected from Create React App
- Chrome extension API (Manifest V2)
- Bootstrap, Sass and jQuery
- Webpack and Jest

## Project structure

| Path | Role |
| --- | --- |
| `public/manifest.json` | Extension manifest |
| `public/injections/` | Scripts meant to run inside the target page |
| `src/App.js` | Popup layout |
| `src/components/ColorSelect.js` | Color picker and call to the Chrome API |
