# Flexbox Parkeringsgarage

This HTML and CSS exercise uses Flexbox to arrange eight parking spaces. At full width, the garage fits four cars per row. As the screen narrows, the spaces wrap onto new rows and each car stays centered in its spot.

![Eight cars parked in two rows of four, with orange dashed lines marking each space](images/flexbox-garage.png)

## Try it locally

Open [övning1.html](övning1.html) in a browser and resize the window to see the layout change. No installation or build step is needed.

## How the layout works

The [stylesheet](garage-flex.css) uses Flexbox at two levels.

- `.garage-floor` arranges the parking spaces in rows. Each space starts at `170px` and grows to share the available room, with a `10px` gap between spaces.
- `.parking-spot` centers its car horizontally and vertically using `justify-content` and `align-items`.

The car emoji scales with the width of its parking space. CSS filters give the cars different colors.
