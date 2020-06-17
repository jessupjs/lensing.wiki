## Lensing

### 16 Jun 20
1. Several optimizations / reworkins
2. Fisheye mag added with some res power (at expense of performance)
<br>a. Old "fisheye" - relabeled as "plateau"
<br>b. TODO - check for any new zoom/pan bugs after update

<img src="https://user-images.githubusercontent.com/36556988/84841883-a658ee00-b011-11ea-8c64-bf4196212b5c.png"
width="600">


### 10 Jun 20

1. Build of button controls
2. Adding in filters (some from NIST)
3. Working toward a fisheye mag
<br>a. Black space represents distortion area
<br>b. Build process will disable several other features

<img src="https://user-images.githubusercontent.com/36556988/84343330-dfa6df00-ab75-11ea-9869-4c1217de2a34.png" width="400">

### 3 Jun 20
1. Hi res mag added with hidden "floating" canvas
<br>a. Need to evaluate performance of cloning v. $.Navigator source hack (probs acceptable)
<br>b. Accidentally broke some mag keyboard controls ... will fix!

<img src="https://user-images.githubusercontent.com/36556988/83712282-63e7e800-a5f3-11ea-89f6-b6fb6f67c68a.png" width=300>

### 31 May 20
1. Update readme.md to run app w playground settings
2. Key functionality added
<br>a. Major *TODOs* on magnification
<br>&nbsp; i. Clone Seadragon to improve mag quality - insights @[OpenSeadragonMagnfier](https://github.com/picturae/OpenSeadragonMagnifier/blob/master/src/magnifier.js)
<br>&nbsp; ii. Fisheye distortion

<img src="https://user-images.githubusercontent.com/36556988/83366507-87096200-a37d-11ea-8ae5-3a087a1cecef.png" width=800>


### 26 May 20
1. Filter moved to lens in canvas overlay

<img src="https://user-images.githubusercontent.com/36556988/83026485-4b793b80-9ffd-11ea-86c9-396ff2c2e01e.png" width=400>

### 20 May 20
1. Filter options added
<br>a. "Lensing" instance generates "LFilters" and "LFilterBox" objects
<br>b. Proof of concept filters include: R G B C M Y
<br>c. Explored [OSd filtering plugin](https://github.com/usnistgov/OpenSeadragonFiltering/blob/master/openseadragon-filtering.js) but did not use (my impression was that intended use case is for full overlay) - will consider including filtering methods.
<br>d. To discuss: helpful filtering options

<img src="https://user-images.githubusercontent.com/36556988/82499705-28f89700-9ac0-11ea-9c2a-4691a53b4456.png" width=600>

### 19 May 20
1. Lens dev. playground starter setup w three basic structures:
<br>a. An OpenSeadragon viewer object
<br>b. A "Lensing" overlay
<br>c. A temporary test canvas to represent lens effects and other image manipulations

<img src="https://user-images.githubusercontent.com/36556988/82364877-e1014380-99dd-11ea-9b2d-3b794d293cdc.png" width=800>


