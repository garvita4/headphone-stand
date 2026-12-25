# Modular Magnetic Desk Dock & LED Headphone Stand

![Final Cad view](images/FINAL1.png)
![Final Cad view](images/FINAL2.png)
![Final Cad view](images/FINAL3.png)
![Final Cad view](images/FINAL4.png)

My desk was a mess of cables, a phone leaning on a book, and headphones just lying on the table. So I made one dock for all of it. It's a 3D printed base tray with a battery inside, and the headphone stand, phone stand and watch stand all snap onto it with small magnets, so I can move them around whenever I want. The headphone stand has a blue LED strip, and there's a secret compartment on the right side with a false bottom. 

The design is split into four sections:

1. Main Base Dock (BASE_TRAY):
   * Battery bay: a slot in the middle of the tray for a small 3.7V LiPo battery (or a slim powerbank).
   * Rear cutouts: a slot for the TP4056 USB-C charging board and a slot for a mini slide switch that turns the LEDs on and off.
   * Top deck and underside: PCB trace lines debossed 0.35mm into the front-left (`REV 1.0 // '26`), just for looks. 4mm wire channels run underneath, and there are recesses for the silicone feet.
2. Secret Compartment (HIDDENPLATE):
   * The right side of the tray has a deep catch-all pocket (8mm deep, with 4.5mm corner support pads). A 2.5mm false floor drops in over it and is held down by a hidden magnet pair. There's a finger notch at the back to lift it out.
   * The Straw Hat Jolly Roger is engraved 0.5mm deep on the underside of the lid, because I like One Piece.
3. LED Headphone Stand (HEADPHONE_STAND):
   * A tall arch that locks onto the rear-center magnets of the base. There's a recessed vertical channel along the inner curve for the LED strip and a diffuser.
4. Phone Stand and Watch Stand (PHONE_STAND, WATCH_STAND):
   * PHONE_STAND snaps onto the left side of the deck and holds the phone upright.
   * WATCH_STAND snaps onto the rear-right of the deck, holds a watch charger puck, and has a cutout so the cable can go out the back.

## Hardware Required

* Neodymium Magnets (4mm × 2mm): for every snap-on connection and the hidden lid. They go into 4.2mm × 2.1mm pockets on the base, under each stand, and in the lid.
* Super Glue (Cyanoacrylate adhesive): for the magnets, the electronics, and the LED diffuser.
* 5V Blue COB LED Strip: goes in the vertical channel of the headphone stand.
* TP4056 Type-C Charging Module: charges the battery over USB-C.
* 3.7V LiPo Battery: sits in the middle bay and powers the LEDs.
* Mini Slide Switch: turns the LEDs on and off.
* Silicone Bumper Feet (8mm): so the dock doesn't slide around.
* Hookup Wire (26-28 AWG): to connect the TP4056, switch, battery and LED strip.
* LED diffuser strip (translucent): snaps over the LED channel. Not in the price list below, so add a little for this and the wire.
* A soldering iron and a smartwatch charging puck (if you want the watch stand).

## Assembly Instructions

### Part 1: Preparing the Main Base (BASE_TRAY)

#### 1. Join the Base Tray and Install the Bottom Magnets & Silicone Feet
- Because `BASE_TRAY` is too wide for a standard print bed, split it in half in your slicer before printing, then align the two halves flat on a table and join them together using super glue. Let the seam set completely before moving on.
- Flip `BASE_TRAY` upside down.
- Stick the 8mm silicone bumper dots into the four corner recesses on the bottom.
- Find the magnet holes under the phone stand pad, the watch stand pad, the headphone stand pad, and the corner of the secret pocket. Put a small drop of super glue in each and press a 4mm × 2mm magnet in until it's flush.

> IMPORTANT: Keep the polarity the same on every upward-facing magnet on the base, otherwise the stands will repel instead of snap. Test each magnet against the matching stand before gluing. 

![Base Tray Bottom Wire Channels](images/BASETRAYBOTTOM.png)

#### 2. Wire the TP4056, Switch and Battery
* Press the TP4056 into the rear USB-C cutout so the port sits flush with the back wall, and fix it with a dab of glue.
* Snap the mini slide switch into the slot next to it.
* Solder 26-28 AWG wires from the battery to B+ and B- on the TP4056.
* Solder the OUT+ and OUT- wires through the slide switch, then run them along the 4mm channels on the underside up to the headphone stand contact pad.
* Put the battery in the center bay.

> CAUTION: Double check that the battery polarity is right before you plug in a charger. A reversed LiPo can kill the TP4056 or worse.

![Rear Charging and Switch Cutout](images/REARCUTOUT.png)

### Part 2: Secret Compartment and False-Bottom Lid (HIDDENPLATE)

#### 1. Print Orientation
> IMPORTANT PRINT NOTE: Print HIDDENPLATE with the engraving facing UP, so the smooth flat side is on the build plate. This keeps the 0.5mm engraved lines sharp and stops the first layer from squishing them.

#### 2. Install the Hidden Latch Magnet
* Check the polarity against the magnet already glued inside the right-hand pocket of BASE_TRAY.
* Glue the matching 4mm × 2mm magnet into the pocket on the underside of HIDDENPLATE.
* Drop HIDDENPLATE into the right-hand pocket so it rests on the 4.5mm corner support pads.
* To open it, use the notch at the back and pop it up with a fingernail.

![Secret Compartment and Lid](images/HIDDENPLATE.png)

### Part 3: Assembling the LED Headphone Stand (HEADPHONE_STAND)

#### 1. Mount the LED Strip and Diffuser
* Cut the 5V blue COB LED strip to the length of the inner vertical channel.
* Feed the power leads down through the small wire hole at the bottom of the stand.
* Peel the adhesive backing off the strip and press it flat into the channel.
* Snap the translucent diffuser over the channel to soften the glow.

![Headphone Stand LED Channel](images/HEADPHONESTAND.png)

#### 2. Install the Base Magnets
* Flip HEADPHONE_STAND upside down and check the magnet polarity against the matching pad on BASE_TRAY.
* Glue the 4mm × 2mm magnets into the pockets on the underside.

> CAUTION: Let the glue cure fully before you snap the stand onto the dock, or the magnets can pull out of their pockets and stick to the base.

### Part 4: Attaching the Phone and Watch Stands (PHONE_STAND and WATCH_STAND)

#### 1. Glue the Magnets
* Check the polarity against the left pad and the rear-right pad on BASE_TRAY first.
* Put a tiny drop of super glue in the bottom magnet pockets of both stands, press the magnets in flush, and let them dry.

![Phone and Watch Stands](images/STANDS.png)

#### 2. Route the Watch Charger Cable
* Press the smartwatch charging puck into the circular recess on WATCH_STAND.
* Tuck the cable into the slot at the back.
* Snap WATCH_STAND and PHONE_STAND onto their pads on BASE_TRAY.

## Bill of Materials (BOM)

| Part | Description | Qty | Unit Price | Total | Vendor / Link |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Magnet (4mm × 2mm)** | Magnetic module mounting and hidden lid | 20 | $0.07 | $1.40 | [onlyscrews](https://onlyscrews.in/products/4mm-diameter-neodymium-disc-magnets-n35?variant=51058762219833) |
| **Super Glue** | Magnets and electronics | 1 | $0.49 | $0.49 | [onlyscrews](https://onlyscrews.in/products/kwality-777-non-whitening-extremely-strong-bonding-adhesive-20g) |
| **TP4056 Type-C Module** | USB-C LiPo charging board | 1 | $0.19 | $0.19 | [quartz](https://quartzcomponents.com/products/tp4056-battery-charging-protection-module-type-c?srsltid=AY6E9616qtBjJyrB2OX6ZFZBStCvkWAX97poUGw46Sn32KFcy7ZAeoYz) |
| **5V Blue COB LED Strip** | Headphone stand lighting | 1 | $18.94 | $18.94 | [amazon](https://www.amazon.in/UVTaoYuan-Non-Dimmable-Brightness-Flexible-Backlight/dp/B0CX4MTTH6) |
| **3.7V LiPo Battery** | Power supply | 1 | $1.67 | $1.67 | [quartz](https://quartzcomponents.com/products/3-7v-800mah-li-po-rechargeable-battery?variant=42592069026026&country=IN&currency=INR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gad_source=1&gad_campaignid=20393598841&gbraid=0AAAAACPPFdPnAwEbB6OMyE6lOxiJ73YBL&gclid=CjwKCAiA_vPYBhA4EiwAiexW8j00lrMVy7teeyaQX8q5EYWyn8N0pHYgywutpOvp_qHfT8J2DsoIpBoCE1cQAvD_BwE) |
| **Mini Slide Switch** | LED power toggle | 1 | $0.10 | $0.10 | [robu](https://robu.in/product/1-month-warranty-257/?gad_source=1&gad_campaignid=17427802703&gbraid=0AAAAADvLFWdw0z6xbqKuo_Iep_K6aMvvf&gclid=CjwKCAiA_vPYBhA4EiwAiexW8osy4Fij82wojgooQ4vP2h2kvx40p8CvZOvrCx5sGDRyss3mJC2AMBoCuGAQAvD_BwE) |
| **3D Printed Parts** | `BASE_TRAY`, `HIDDENPLATE`, `HEADPHONE_STAND`, `PHONE_STAND`, `WATCH_STAND` | 1 | $17.00 | $17.00 | [printlegion.hackclub](https://printlegion.hackclub.com/)(https://hackclub.slack.com/archives/C083P4FJM46/p1798044323382939)|
| **Tax & Shipping** | For the whole order | - | - | $0.00 | - |
| **Total** | | | | **$39.79** | |