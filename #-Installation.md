First of all, download flyingfox from release page.

## userChrome

- Go to about:config and set toolkit.legacyUserProfileCustomizations.stylesheets to true. 
- extract and copy `chrome/` directory in your userprofile folder. If you don't know where your profile directory is, type `about:support` in firefox urlbar and hit enter > look for `Profile Directory`. 

<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-profile-dir.png"></p>

## treestyletab CSS

- install treestyletab from [here](https://addons.mozilla.org/en-US/firefox/addon/tree-style-tab/)
- press `ctrl+shift+a`and go to treestyletab preferences.
- Appearance > text direction > **select `left side` if you're using static sidebar, and `right side` if hover sidebar**. 
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-tst-direction.png"></p>
- Appearance > themes > `No Decoration` 
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-tst-theme.png"></p>
- Advanced > Extra style rule > 
  - Either paste `treestyletab/custom.css` in the text area at the bottom 
  - or select "Load from File" and select `treestyletab/custom.css`
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-tst-css.png"></p>

### Sidebar Hover
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/demo-hover.gif"</p>

### Sidebar Static
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/demo-static.gif"</p>