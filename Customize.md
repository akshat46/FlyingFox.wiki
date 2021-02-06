Most of the customization can be done with [Firefox app](firefox.netlify.app). 

## 1. Colors

Flyingfox themes almost entirety of firefox using 14 main colors. 

- dark-base, dark-[0-4]
- light-base, light-[0-4]
- accent, red, yellow, green

<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/palette.png"></p>

Light theme uses same colors but reverses their usage. 

<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/sh-light.png"></p>

To change TST theme to light, see TST customization. 

## Tabs

Flyingfox includes tabline by default which can be hidden either with the app, or by importing `hide-tabline.css`. Following variables are available in `config.css` for tabline: 
- animation duration: `--tl-animation-duration`
- selected tab gradient: `--tl-tab-background-gradient` Leave this commented out if you don't want gradient. Solid color wont work if this value is set, or defined and left empty. 

## Sidebar


