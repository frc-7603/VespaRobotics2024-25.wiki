# PhotonVision Colour & Shape Recognition

PhotonVision is capable of recognizing both shapes and colours.

# Setting up PhotonVision with shapes and colors

## Contours tab
<img width="1132" alt="Contours Tab" src="https://github.com/user-attachments/assets/0483b796-a915-48d8-a0bb-1a51def89164" />

`Target Orientation`: `Landscape` (Others may work; not tested)

`Target Sort` (`0-4000`): Changes the order in which targets are sorted

`Area` (`0-100`): The Minimum/Maximum `area` of the given `shape`

`Fullness` (`0-66`): The required `fullness` of the shape (the threshold of how full the shape needs to be to be considered a shape)

`Speckle Rejection` (`4`): How many `speckles` should be rejected

`Target Shape` (`Circle`): The `shape` that needs to be detected

`Circle match distance` (`5`): How close the centroid of a contour must be to the center of the circle in order for them to be matched

`Max Canny Threshold` (`90`): Sets the amount of change between pixels needed to be considered an `edge`

`Shape Accuracy` (`10`): How accurate a `target` must be in order to be detected as a `shape`

`Radius` (`100`): Percentage of the frame that the `radius` of the circle represents

## Threshold Tab

<img width="1140" alt="Threshold Tab" src="https://github.com/user-attachments/assets/86f16348-9ef6-4f53-b893-a2ac0b871732" />

`Hue` (`58-91`, `Green to Light Blue`): The range the `hue` must be in order to be detected

`Saturation` (`133-255`): The range the `saturation` must be in order to be detected

`Value` (`32-207`): The `darkness` value range of the `color` needs to be in order to be detected

`Invert Hue` (`False`): Inverts hue

## Targets

<img width="1439" alt="Targets Tab" src="https://github.com/user-attachments/assets/30743f06-a30e-4ffc-8703-64e8fe887c3a" />
