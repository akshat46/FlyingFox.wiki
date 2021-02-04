First of all, download flyingfox from release page.

## userChrome

- Go to about:config and set toolkit.legacyUserProfileCustomizations.stylesheets to true. 
- extract and copy `chrome/` directory in your userprofile folder. If you don't know where your profile directory is, type `about:support` in firefox urlbar and hit enter > look for `Profile Directory`. 

## treestyletab CSS

- install treestyletab from [here](https://addons.mozilla.org/en-US/firefox/addon/tree-style-tab/)
- press `ctrl+shift+a`and go to treestyletab preferences.
- Appearance > text direction > select `left side` if you're using userchrome-static, and `right side` if userchrome-hover. 
- Appearance > themes > `No Decoration` 
- Advanced > Extra style rule > 
  - Either paste `treestyletab/custom.css` in the text area at the bottom 
  - or select "Load from File" and select `treestyletab/custom.css`