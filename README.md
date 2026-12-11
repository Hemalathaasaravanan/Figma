# Ex09 Event Registration Web Application
## Date: 11.12.2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

```
index.html

1..
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="image" src="img/image-1.png" />
<img class="img" src="img/image-2.png" />
<button class="toggle-button" ><div class="content" ><div class="state-layer" ><img class="icon" src="img/icon.svg" />
<div class="label" >Login</div></div></div></button>
<button class="content-wrapper" ><div class="content" ><div class="state-layer" ><img class="icon" src="img/image.svg" />
<div class="label" >Register</div></div></div></button></div>
</body>
</html>

2..
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="whatsapp-image" src="img/whatsapp-image-2026-12-09-at-7-07-17-PM-1.png" />
<div class="text-wrapper" >Live Support:</div>
<div class="div" >Win exciting rewards.</div>
<p class="p" >show yor skills on the field.</p>
<div class="EVENT-FEATURES" ><br/>EVENT&nbsp;&nbsp; FEATURES</div>
<div class="text-wrapper-2" >Competitive Matches:</div>
<div class="text-wrapper-3" >Team Participation:</div>
<p class="text-wrapper-4" >Play together , grow together.</p>
<div class="text-wrapper-5" >Attractive Prizes:</div>
<div class="text-wrapper-6" >Fair Play:</div>
<div class="text-wrapper-7" >Respect. Support. Enjoy</div>
<div class="text-wrapper-8" >Feel the energy</div>
<div class="text-wrapper-9" >Play. Team. Win</div>
<img class="img" src="img/whatsapp-image-2026-12-09-at-7-21-50-PM-2.png" /></div>
</body>
</html>

3..
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="image" src="img/image-3.png" />
<div class="text-wrapper" >REGISTRATION FORM</div>
<div class="div" >Name</div>
<div class="text-wrapper-2" >:</div>
<div class="text-wrapper-3" >Age</div>
<div class="input-chip" ><div class="state-layer" ><div class="label-text" >Enter your Gender</div></div></div>
<div class="text-wrapper-4" >Roll No</div>
<div class="text-wrapper-5" >Dept</div>
<img class="whatsapp-image" src="img/whatsapp-image-2026-12-09-at-7-21-50-PM-1.png" />
<div class="text-wrapper-6" >Gender :</div>
<div class="text-wrapper-7" >:</div>
<div class="text-wrapper-8" >:</div>
<div class="assistive-chip" ><div class="label-text-wrapper" ><div class="label-text" >Enter your Dept</div></div></div>
<div class="text-wrapper-9" >Team Name :</div>
<div class="text-wrapper-10" >:</div>
<div class="state-layer-wrapper" ><div class="div-wrapper" ><div class="label-text" >Enter your Team name</div></div></div>
<div class="text-wrapper-11" >Email ID :</div>
<div class="assistive-chip-2" ><div class="label-text-wrapper" ><div class="label-text" >Enter your Email</div></div></div>
<div class="text-wrapper-12" >Contact No :</div>
<div class="assistive-chip-3" ><div class="state-layer-2" ><div class="label-text" >Enter your Contact no.</div></div></div>
<button class="button-liquid-glass" ><div class="BG" ><div class="white-backing" ></div>
<div class="tint" ></div>
<div class="glass-effect" ></div></div>
<div class="text" ><div class="symbol" >Register</div></div></button>
<div class="filter-chip" ><div class="state-layer-3" ><div class="label-text" >Enter you name</div></div></div>
<div class="assistive-chip-4" ><div class="state-layer-3" ><div class="label-text" >Enter your Age</div></div></div>
<div class="assistive-chip-5" ><div class="state-layer-3" ><div class="label-text" >Enter your Roll No.</div></div></div></div>
</body>
</html>

4..
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="whatsapp-image" src="img/whatsapp-image-2026-12-09-at-7-07-18-PM-1.png" />
<div class="text-wrapper" >Thank you</div>
<img class="img" src="img/whatsapp-image-2026-12-09-at-7-21-50-PM-3.png" />
<p class="for-registering-with" >For Registering with <br/><br/>Saveetha Football Club</p>
<p class="div" >__See you on the field!__</p></div>
</body>
</html>


global.css

1..
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Roboto", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Roboto";
  src: local("Roboto");
}

2..
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Fascinate Inline-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fascinate Inline-Regular";
  src: local("Fascinate Inline-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Fanwood Text-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fanwood Text-Regular";
  src: local("Fanwood Text-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Faster One-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Faster One-Regular";
  src: local("Faster One-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Exile-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Exile-Regular";
  src: local("Exile-Regular");
}

3..
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Zilla Slab Highlight-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Zilla Slab Highlight-Regular";
  src: local("Zilla Slab Highlight-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Zen Dots-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Zen Dots-Regular";
  src: local("Zen Dots-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Roboto", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Roboto";
  src: local("Roboto");
}
/* @FONTWARNING[{"type": "restricted", "family": "SF Pro-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "SF Pro-Medium";
  src: local("SF Pro-Medium");
}

4..
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Fontdiner Swanky-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fontdiner Swanky-Regular";
  src: local("Fontdiner Swanky-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Fondamento-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Fondamento-Regular";
  src: local("Fondamento-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Freckle Face-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Freckle Face-Regular";
  src: local("Freckle Face-Regular");
}


style.css

1..
.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .image {
  height: 917px;
  aspect-ratio: 0.5;
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  object-fit: cover;
}

.android-compact .img {
  height: 124px;
  aspect-ratio: 3.33;
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  object-fit: cover;
}

.android-compact .toggle-button {
  all: unset;
  box-sizing: border-box;
  display: flex;
  width: 220px;
  height: 48px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 224px;
  left: 96px;
}

.android-compact .content {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  background-color: var(--iris-60);
  border-radius: 100px;
  overflow: hidden;
}

.android-compact .state-layer {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 16px;
  position: relative;
  flex: 0 0 auto;
}

.android-compact .icon {
  position: relative;
  width: 20px;
  height: 20px;
}

.android-compact .label {
  position: relative;
  display: flex;
  align-items: center;
  width: fit-content;
  margin-top: -1px;
  font-family: var(--m3-label-large-font-family);
  font-weight: var(--m3-label-large-font-weight);
  color: #49454f;
  font-size: var(--m3-label-large-font-size);
  letter-spacing: var(--m3-label-large-letter-spacing);
  line-height: var(--m3-label-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-label-large-font-style);
}

.android-compact .content-wrapper {
  all: unset;
  box-sizing: border-box;
  display: flex;
  width: 220px;
  height: 48px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 328px;
  left: 96px;
}

2..
.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 413px;
  min-height: 917px;
  position: relative;
}

.android-compact .whatsapp-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 413px;
  height: 917px;
  aspect-ratio: 0.46;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 526px;
  left: 7px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fascinate Inline-Regular", Helvetica;
  font-weight: 400;
  color: #282828;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .div {
  position: absolute;
  top: 386px;
  left: 38px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fanwood Text-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .p {
  position: absolute;
  top: 216px;
  left: 38px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fanwood Text-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .EVENT-FEATURES {
  position: absolute;
  top: 117px;
  left: 0;
  width: 413px;
  height: 36px;
  font-family: "Faster One-Regular", Helvetica;
  font-weight: 400;
  color: #09f69b;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 182px;
  left: 0;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fascinate Inline-Regular", Helvetica;
  font-weight: 400;
  color: #0a0902;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 271px;
  left: 2px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fascinate Inline-Regular", Helvetica;
  font-weight: 400;
  color: #282828;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 303px;
  left: 38px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fanwood Text-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 356px;
  left: 2px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fascinate Inline-Regular", Helvetica;
  font-weight: 400;
  color: #282828;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 441px;
  left: 2px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fascinate Inline-Regular", Helvetica;
  font-weight: 400;
  color: #282828;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .text-wrapper-7 {
  position: absolute;
  top: 473px;
  left: 38px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fanwood Text-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .text-wrapper-8 {
  position: absolute;
  top: 560px;
  left: 44px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fanwood Text-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .text-wrapper-9 {
  position: absolute;
  top: 615px;
  left: 41px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Exile-Regular", Helvetica;
  font-weight: 400;
  color: #a31212;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 413px;
  height: 124px;
  aspect-ratio: 3.33;
  object-fit: cover;
}

3..
.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 0.5;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 137px;
  left: 81px;
  font-family: "Zilla Slab Highlight-Regular", Helvetica;
  font-weight: 400;
  color: #fffdfd;
  font-size: 24px;
  text-align: center;
  letter-spacing: -0.48px;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 195px;
  left: 0;
  width: 116px;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #fffdfd;
  font-size: 24px;
  text-align: center;
  letter-spacing: -0.48px;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  top: 195px;
  letter-spacing: -0.48px;
  line-height: normal;
  position: absolute;
  left: 140px;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 435px;
  left: 43px;
  width: 118px;
  height: 29px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0.1px;
  line-height: 20px;
}

.android-compact .input-chip {
  display: flex;
  width: 217px;
  height: 28px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 380px;
  left: 175px;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cac4d0;
}

.android-compact .state-layer {
  padding: 6px 12px;
  margin-top: -2px;
  margin-bottom: -2px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.android-compact .label-text {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: fit-content;
  margin-top: -1px;
  font-family: var(--m3-label-large-font-family);
  font-weight: var(--m3-label-large-font-weight);
  color: var(--iris-100);
  font-size: var(--m3-label-large-font-size);
  text-align: center;
  letter-spacing: var(--m3-label-large-letter-spacing);
  line-height: var(--m3-label-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-label-large-font-style);
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 262px;
  left: 10px;
  width: 116px;
  aspect-ratio: 3.55;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: -0.48px;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 327px;
  left: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #f6f4f4;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0.1px;
  line-height: 20px;
  white-space: nowrap;
}

.android-compact .whatsapp-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 125px;
  aspect-ratio: 3.33;
  object-fit: cover;
}

.android-compact .text-wrapper-6 {
  position: absolute;
  top: 379px;
  left: 22px;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: -0.48px;
  line-height: normal;
}

.android-compact .text-wrapper-7 {
  top: 317px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  letter-spacing: 0.1px;
  line-height: 20px;
  white-space: nowrap;
  position: absolute;
  left: 140px;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
}

.android-compact .text-wrapper-8 {
  top: 257px;
  letter-spacing: -0.48px;
  line-height: normal;
  position: absolute;
  left: 140px;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
}

.android-compact .assistive-chip {
  display: flex;
  width: 212px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 317px;
  left: 180px;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cac4d0;
}

.android-compact .label-text-wrapper {
  display: inline-flex;
  height: 32px;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 6px 16px;
  position: relative;
  flex: 0 0 auto;
}

.android-compact .text-wrapper-9 {
  position: absolute;
  top: 486px;
  left: 16px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #f9f0f0;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0.1px;
  line-height: 20px;
  white-space: nowrap;
}

.android-compact .text-wrapper-10 {
  top: 440px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  letter-spacing: 0.1px;
  line-height: 20px;
  white-space: nowrap;
  position: absolute;
  left: 140px;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
}

.android-compact .state-layer-wrapper {
  width: 166px;
  top: 480px;
  left: 226px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cac4d0;
}

.android-compact .div-wrapper {
  height: 32px;
  padding: 6px 16px;
  margin-left: -4.5px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.android-compact .text-wrapper-11 {
  position: absolute;
  top: 536px;
  left: 16px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0.1px;
  line-height: 20px;
  white-space: nowrap;
}

.android-compact .assistive-chip-2 {
  width: 226px;
  top: 536px;
  left: 166px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cac4d0;
}

.android-compact .text-wrapper-12 {
  position: absolute;
  top: 590px;
  left: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Zen Dots-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0.1px;
  line-height: 20px;
  white-space: nowrap;
}

.android-compact .assistive-chip-3 {
  width: 166px;
  top: 584px;
  left: 226px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cac4d0;
}

.android-compact .state-layer-2 {
  height: 32px;
  padding: 6px 16px;
  margin-left: -4px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.android-compact .button-liquid-glass {
  all: unset;
  box-sizing: border-box;
  display: flex;
  width: 205px;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 16px 20px;
  position: absolute;
  top: 753px;
  left: 123px;
  border-radius: 1000px;
}

.android-compact .BG {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  border-radius: 1000px;
  box-shadow:
    0px 8px 15px #00000005,
    -1.25px 0px 0px -0.75px #e6e6e6,
    1.25px 0px 0px -0.75px #e6e6e6;
}

.android-compact .white-backing {
  position: absolute;
  width: calc(100% + 1px);
  height: calc(100% + 1px);
  top: 0;
  left: 0;
  background-color: #1f52ee;
  border-radius: 1000px;
  opacity: 0.94;
}

.android-compact .tint {
  position: absolute;
  width: calc(100% + 1px);
  height: calc(100% + 1px);
  top: 0;
  left: 0;
  background-color: #d9c355;
  border-radius: 1000px;
}

.android-compact .glass-effect {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  border-radius: 1000px;
  box-shadow:
    inset 0px 40px 30px -40px #e6e6e6,
    inset 0px -40px 10px -40px #282828,
    inset 0px 40px 10px -40px #282828,
    inset 1px 0 0 rgba(255, 255, 255, 0.12),
    inset -1px 0 2px rgba(0, 0, 0, 0.16);
  backdrop-filter: blur(3px) brightness(80%) saturate(97.5%) hue-rotate(-6deg);
  -webkit-backdrop-filter: blur(3px) brightness(80%) saturate(97.5%)
    hue-rotate(-6deg);
}

.android-compact .text {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  border-radius: 100px;
}

.android-compact .symbol {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: fit-content;
  margin-top: -1px;
  font-family: "SF Pro-Medium", Helvetica;
  font-weight: 500;
  color: #ffffff;
  font-size: 17px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .filter-chip {
  display: flex;
  width: 212px;
  height: 28px;
  align-items: center;
  justify-content: center;
  position: absolute;
  top: 196px;
  left: 180px;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: var(--fuschia-60);
}

.android-compact .state-layer-3 {
  height: 32px;
  padding: 6px 16px;
  margin-top: -2px;
  margin-bottom: -2px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.android-compact .assistive-chip-4 {
  width: 217px;
  height: 28px;
  top: 436px;
  left: 175px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cac4d0;
}

.android-compact .assistive-chip-5 {
  width: 212px;
  height: 28px;
  top: 262px;
  left: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid;
  border-color: #cac4d0;
}

4..
.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .whatsapp-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 0.5;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 183px;
  left: 25px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Fontdiner Swanky-Regular", Helvetica;
  font-weight: 400;
  color: #fffa00;
  font-size: 64px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.android-compact .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 128px;
  aspect-ratio: 3.33;
  object-fit: cover;
}

.android-compact .for-registering-with {
  position: absolute;
  top: 258px;
  left: 40px;
  width: 332px;
  height: 54px;
  font-family: "Fondamento-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
}

.android-compact .div {
  position: absolute;
  top: 409px;
  left: 16px;
  height: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Freckle Face-Regular", Helvetica;
  font-weight: 400;
  color: #fffa00;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}


styleguide.css

1..
:root {
  --iris-60: rgba(165, 166, 246, 1);
  --m3-label-large-font-family: "Roboto", Helvetica;
  --m3-label-large-font-weight: 500;
  --m3-label-large-font-size: 14px;
  --m3-label-large-letter-spacing: 0.10000000149011612px;
  --m3-label-large-line-height: 20px;
  --m3-label-large-font-style: normal;
  --m3-schemes-on-surface-variant: rgba(73, 69, 79, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-m3-mode="light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-m3-mode="light"] {
  --m3-schemes-on-surface-variant: rgba(73, 69, 79, 1);
}

[data-m3-mode="light-high-contrast"] {
  --m3-schemes-on-surface-variant: rgba(37, 35, 43, 1);
}

[data-m3-mode="light-medium-contrast"] {
  --m3-schemes-on-surface-variant: rgba(69, 65, 74, 1);
}

[data-m3-mode="dark"] {
  --m3-schemes-on-surface-variant: rgba(202, 196, 208, 1);
}

[data-m3-mode="dark-high-contrast"] {
  --m3-schemes-on-surface-variant: rgba(255, 249, 255, 1);
}

[data-m3-mode="dark-medium-contrast"] {
  --m3-schemes-on-surface-variant: rgba(206, 200, 212, 1);
}

[data-m3-mode="monochrome-LT"] {
  --m3-schemes-on-surface-variant: rgba(71, 71, 71, 1);
}

[data-m3-mode="monochrome-DT"] {
  --m3-schemes-on-surface-variant: rgba(198, 198, 198, 1);
}

[data-m3-mode="pink-LT"] {
  --m3-schemes-on-surface-variant: rgba(80, 67, 72, 1);
}

[data-m3-mode="pink-DT"] {
  --m3-schemes-on-surface-variant: rgba(212, 194, 199, 1);
}

[data-m3-mode="rose-LT"] {
  --m3-schemes-on-surface-variant: rgba(82, 67, 69, 1);
}

[data-m3-mode="rose-DT"] {
  --m3-schemes-on-surface-variant: rgba(215, 194, 195, 1);
}

[data-m3-mode="red-LT"] {
  --m3-schemes-on-surface-variant: rgba(83, 67, 65, 1);
}

[data-m3-mode="red-DT"] {
  --m3-schemes-on-surface-variant: rgba(216, 194, 190, 1);
}

[data-m3-mode="orange-LT"] {
  --m3-schemes-on-surface-variant: rgba(82, 68, 60, 1);
}

[data-m3-mode="orange-DT"] {
  --m3-schemes-on-surface-variant: rgba(215, 194, 184, 1);
}

[data-m3-mode="yellow-LT"] {
  --m3-schemes-on-surface-variant: rgba(77, 70, 57, 1);
}

[data-m3-mode="yellow-DT"] {
  --m3-schemes-on-surface-variant: rgba(208, 197, 180, 1);
}

[data-m3-mode="chartreuse-LT"] {
  --m3-schemes-on-surface-variant: rgba(71, 72, 59, 1);
}

[data-m3-mode="chartreuse-DT"] {
  --m3-schemes-on-surface-variant: rgba(200, 199, 183, 1);
}

[data-m3-mode="green-LT"] {
  --m3-schemes-on-surface-variant: rgba(66, 73, 64, 1);
}

[data-m3-mode="green-DT"] {
  --m3-schemes-on-surface-variant: rgba(193, 201, 190, 1);
}

[data-m3-mode="teal-LT"] {
  --m3-schemes-on-surface-variant: rgba(63, 73, 70, 1);
}

[data-m3-mode="teal-DT"] {
  --m3-schemes-on-surface-variant: rgba(190, 201, 197, 1);
}

[data-m3-mode="cyan-LT"] {
  --m3-schemes-on-surface-variant: rgba(64, 72, 75, 1);
}

[data-m3-mode="cyan-DT"] {
  --m3-schemes-on-surface-variant: rgba(191, 200, 204, 1);
}

[data-m3-mode="blue-LT"] {
  --m3-schemes-on-surface-variant: rgba(68, 70, 79, 1);
}

[data-m3-mode="blue-DT"] {
  --m3-schemes-on-surface-variant: rgba(197, 198, 208, 1);
}

[data-m3-mode="indigo-LT"] {
  --m3-schemes-on-surface-variant: rgba(71, 70, 79, 1);
}

[data-m3-mode="indigo-DT"] {
  --m3-schemes-on-surface-variant: rgba(200, 197, 208, 1);
}

[data-m3-mode="purple-LT"] {
  --m3-schemes-on-surface-variant: rgba(74, 69, 78, 1);
}

[data-m3-mode="purple-DT"] {
  --m3-schemes-on-surface-variant: rgba(203, 196, 207, 1);
}

3..
:root {
  --iris-100: rgba(93, 95, 239, 1);
  --fuschia-60: rgba(252, 221, 236, 1);
  --m3-label-large-font-family: "Roboto", Helvetica;
  --m3-label-large-font-weight: 500;
  --m3-label-large-font-size: 14px;
  --m3-label-large-letter-spacing: 0.10000000149011612px;
  --m3-label-large-line-height: 20px;
  --m3-label-large-font-style: normal;
  --m3-schemes-outline-variant: rgba(202, 196, 208, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-m3-mode="light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-m3-mode="light"] {
  --m3-schemes-outline-variant: rgba(202, 196, 208, 1);
}

[data-m3-mode="light-high-contrast"] {
  --m3-schemes-outline-variant: rgba(69, 65, 74, 1);
}

[data-m3-mode="light-medium-contrast"] {
  --m3-schemes-outline-variant: rgba(125, 121, 131, 1);
}

[data-m3-mode="dark"] {
  --m3-schemes-outline-variant: rgba(73, 69, 79, 1);
}

[data-m3-mode="dark-high-contrast"] {
  --m3-schemes-outline-variant: rgba(206, 200, 212, 1);
}

[data-m3-mode="dark-medium-contrast"] {
  --m3-schemes-outline-variant: rgba(134, 129, 139, 1);
}

[data-m3-mode="monochrome-LT"] {
  --m3-schemes-outline-variant: rgba(198, 198, 198, 1);
}

[data-m3-mode="monochrome-DT"] {
  --m3-schemes-outline-variant: rgba(71, 71, 71, 1);
}

[data-m3-mode="pink-LT"] {
  --m3-schemes-outline-variant: rgba(212, 194, 199, 1);
}

[data-m3-mode="pink-DT"] {
  --m3-schemes-outline-variant: rgba(80, 67, 72, 1);
}

[data-m3-mode="rose-LT"] {
  --m3-schemes-outline-variant: rgba(215, 194, 195, 1);
}

[data-m3-mode="rose-DT"] {
  --m3-schemes-outline-variant: rgba(82, 67, 69, 1);
}

[data-m3-mode="red-LT"] {
  --m3-schemes-outline-variant: rgba(216, 194, 190, 1);
}

[data-m3-mode="red-DT"] {
  --m3-schemes-outline-variant: rgba(83, 67, 65, 1);
}

[data-m3-mode="orange-LT"] {
  --m3-schemes-outline-variant: rgba(215, 194, 184, 1);
}

[data-m3-mode="orange-DT"] {
  --m3-schemes-outline-variant: rgba(82, 68, 60, 1);
}

[data-m3-mode="yellow-LT"] {
  --m3-schemes-outline-variant: rgba(208, 197, 180, 1);
}

[data-m3-mode="yellow-DT"] {
  --m3-schemes-outline-variant: rgba(77, 70, 57, 1);
}

[data-m3-mode="chartreuse-LT"] {
  --m3-schemes-outline-variant: rgba(200, 199, 183, 1);
}

[data-m3-mode="chartreuse-DT"] {
  --m3-schemes-outline-variant: rgba(71, 72, 59, 1);
}

[data-m3-mode="green-LT"] {
  --m3-schemes-outline-variant: rgba(193, 201, 190, 1);
}

[data-m3-mode="green-DT"] {
  --m3-schemes-outline-variant: rgba(66, 73, 64, 1);
}

[data-m3-mode="teal-LT"] {
  --m3-schemes-outline-variant: rgba(190, 201, 197, 1);
}

[data-m3-mode="teal-DT"] {
  --m3-schemes-outline-variant: rgba(63, 73, 70, 1);
}

[data-m3-mode="cyan-LT"] {
  --m3-schemes-outline-variant: rgba(191, 200, 204, 1);
}

[data-m3-mode="cyan-DT"] {
  --m3-schemes-outline-variant: rgba(64, 72, 75, 1);
}

[data-m3-mode="blue-LT"] {
  --m3-schemes-outline-variant: rgba(197, 198, 208, 1);
}

[data-m3-mode="blue-DT"] {
  --m3-schemes-outline-variant: rgba(68, 70, 79, 1);
}

[data-m3-mode="indigo-LT"] {
  --m3-schemes-outline-variant: rgba(200, 197, 208, 1);
}

[data-m3-mode="indigo-DT"] {
  --m3-schemes-outline-variant: rgba(71, 70, 79, 1);
}

[data-m3-mode="purple-LT"] {
  --m3-schemes-outline-variant: rgba(203, 196, 207, 1);
}

[data-m3-mode="purple-DT"] {
  --m3-schemes-outline-variant: rgba(74, 69, 78, 1);
}

```

## OUTPUT:

![alt text]({1422C1A4-E0C8-4899-8FAD-7A6B0BB89C8C}.png)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
