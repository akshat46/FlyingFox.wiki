First of all, download flyingfox from release page.

## userChrome

- extract and copy `/user.js` file to your profile directory.
- extract and copy `chrome/` directory in your userprofile folder. If you don't know where your profile directory is, type `about:support` in firefox urlbar and hit enter > look for `Profile Directory`. 

<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-profile-dir.png"></p>

## treestyletab CSS

- install treestyletab from [here](https://addons.mozilla.org/en-US/firefox/addon/tree-style-tab/)
- press `ctrl+shift+a`and go to treestyletab preferences.
- Appearance > Sidebar Position > ~~select `left side` if you're using static sidebar, and `right side` if hover sidebar~~ **Make sure "Left Side" is selected**. 
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-tst-direction.png"></p>
- Appearance > themes > `No Decoration` 
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-tst-theme.png"></p>

- Treestyletab types: 

  - `treestyletab/config.css` for static sidebar 

  - `treestyletab/config-hover.css` for hover sidebar.

- Advanced > Extra style rule > 
  - Either paste your chosen css in the text area at the bottom 
  - or select "Load from File" and select the respective tst css file.
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/doc-tst-css.png"></p>

Here's what the different types of sidebars do: 

### Sidebar Hover
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/demo-hover.gif"</p>
<p align="center">Takes up the least space, expands when hovered.</p>

### Sidebar Static
<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/demo-static.gif"</p>
<p align="center">Permanently expanded. Can be toggled with a shortcut. ( <code>ctrl+shift+a</code> > TST > right top cogwheel > extension shortcuts)</p>