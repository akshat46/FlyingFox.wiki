Most of the customization can be done with [Firefox app](firefox.netlify.app). 

## 1. Colors

Flyingfox themes almost entirety of firefox using 14 main colors. 

- dark-base, dark-[0-4]
- light-base, light-[0-4]
- accent, red, yellow, green

<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/palette.png"></p>

Light theme uses same colors but reverses their usage. 

<p align="center"><img width="500" src="https://github.com/akshat46/FlyingFox/blob/v0.1/img/sh-light.png"></p>

[To change TST theme to light, see TST customization.](https://github.com/akshat46/FlyingFox/wiki/Customize/_edit#sidebar-colors)

## 2. Tabs

Flyingfox includes tabline by default which can be hidden either with the app, or by importing `hide-tabline.css`. Following variables are available in `config.css` for tabline: 
- animation duration: `--tl-animation-duration`
- selected tab gradient: `--tl-tab-background-gradient` Leave this commented out if you don't want gradient. Solid color wont work if this value is set, or defined and left empty. 

## 3. Sidebar

### Sidebar Colors

Both hover and static sidebars use the same 14 colors palette for theming and can be generated with flyingfox app. 

**WIP** There is no quick way to enable light theme for TST. You will have to go for each of the color variables and change all the dark colors to light and vice versa. For example, consider this as an excerpt from original state of TST css: 

```CSS
  --dark-base: #192330;
  --dark-1: #233143;
  /* ... */
  --light-base: #afc0d5;
  --light-1: #A1B5CE;
```

Go over each variable that starts with `dark` and `light` and convert it in following manner: 
`--dark-base: #192330;` -> `--light-base: #192330` 

After you are done converting it should look like this: 

```CSS
  --light-base: #192330;
  --light-1: #233143;
  /* ... */
  --dark-base: #afc0d5;
  --dark-1: #A1B5CE;
```

### Sidebar Variables

- Active tab border radius: `--tab-border-radius`
- Animation speed: `--animation-duration` with unit s(seconds) or ms(milliseconds). Set this to 0s if you want to turn all the animations off. 
- Spacing: `--spacing` controls the spacing between all the tabs. 
- Tabs distance from edges: `--distance-from-edges` controls the distance between the tabs, and the borders of the sidebars. Essentially the padding for sidebar.  
- Collapsed sidebar text spacing: `--hover-text-spacing` You *most likely* won't need this. In case text is visible for hover sidebars while they are collapsed, set it to something bigger than `0.1`. The value is factored in exponentially so a few decimal points should be enough. 

