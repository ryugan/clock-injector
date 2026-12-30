# Clock injector

A proof of concept: a Chrome extension, built with React, that adapts a web page I don't own to my own needs.

> **Status:** unfinished proof of concept from 2019, kept as an archive. It uses Manifest V2, which current versions of Chrome no longer support, and its dependencies are out of date.

## The idea

You don't need access to a site's source code to change how it looks and behaves in your own browser. An extension can inject its own scripts into the page, and only you see the result.

Changing the background color was the first test: open the popup, pick a color, and the current page follows. It looks trivial, but once a script can change a color, it can change almost anything on the page: move things around, hide them or add new features.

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
