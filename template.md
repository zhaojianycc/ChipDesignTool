# Device Definition Template

> Fill in the fields below to define a die or package device.
> Paste this entire markdown into the ChipDesignToolv2 page to load it.

## Device Info

- **Name**: `STM32F103C8`
- **Type**: `die`             <!-- die or package -->
- **Die Width**: `5.0`        <!-- mm -->
- **Die Height**: `5.0`       <!-- mm -->
- **Package Width**: `8.0`    <!-- mm, optional for die -->
- **Package Height**: `8.0`   <!-- mm, optional for die -->

## Pads

Pins are numbered counterclockwise starting from the top pin of the left side.
Coordinates are relative to the geometric center (0, 0).

| No. | Name | Side | X (mm) | Y (mm) |
|-----|------|------|--------|--------|
| 1   | VDD  | Left  | -2.500 | -1.575 |
| 2   | PA0  | Left  | -2.500 | -0.525 |
| 3   | PA1  | Left  | -2.500 | 0.525  |
| 4   | PA2  | Left  | -2.500 | 1.575  |
| 5   | PA3  | Bottom| -1.575 | 2.500  |
| 6   | PA4  | Bottom| -0.525 | 2.500  |
| 7   | PA5  | Bottom| 0.525  | 2.500  |
| 8   | PA6  | Bottom| 1.575  | 2.500  |
| 9   | GND  | Right | 2.500  | 1.400  |
| 10  | PA7  | Right | 2.500  | 0.000  |

> Side values: `Top`, `Bottom`, `Left`, `Right`
> If `X (mm)` and `Y (mm)` are omitted, positions are auto-generated.
