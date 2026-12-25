# Adjustable Columns for DokuWiki

**In short:** this plugin lets your visitors make any table column wider or narrower with the mouse, like in the Windows File Explorer. Long text wraps instead of running over the next column. Each visitor's widths are saved in their own browser.

> **Made with the help of an AI assistant (Claude), then tested by us on our own servers.** Please look it over before you use it on an important server.

Full guide with pictures: https://uspartner.ca/guides:columns:start

## What it does

- Works on every table with more than 1 column, on every page.
- Put the mouse on the line between two columns: the pointer becomes ↔.
- Hold a mouse button, move left or right, let go. The column stays that wide.
- Double-click the line to go back to the normal width.
- Nothing is sent anywhere: the widths stay in the visitor's browser (localStorage).

## Install, step by step

1. Log in to your DokuWiki as an administrator.
2. Open **Admin**, then **Extension Manager**.
3. Click the **Manual Install** tab.
4. In **Install from URL**, paste:
   `https://github.com/uspartner/dokuwiki-plugin-adjustablecolumns/archive/refs/heads/main.zip`
5. Click **Install**.
6. Open any page with a table and press **Ctrl + F5** once.

Or by hand: copy the 2 files into a new folder `lib/plugins/adjustablecolumns/` of your wiki.

## Remove it

Admin, Extension Manager, then **Uninstall** next to Adjustable Columns.

## Files

- `plugin.info.txt`: the name card of the plugin.
- `script.js`: the whole plugin (about 5 KB, no other files needed).

## Questions

Ask on https://uspartner.ca or write to support@uspartner.ca.

Made with care by [USPartner.ca](https://uspartner.ca), free guides and tools for people who run their own websites and servers.
