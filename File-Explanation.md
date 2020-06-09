# OpeNITHM File Explanations

This page is to help you figure out what all these files you'll be printing are!

## Frame

The frame consist of 3 pieces, show in the image below:

[[images/frame.png]]

Print orientation is top side down.

## Keys

As of the most recent release (2020-06), the suggested build method utilizes a dual layer approach. There is one, large layer of acrylic on top to provide a flat play surface. Underneath are 16 individual key acrylic pieces to diffuse the LEDs.

Currently, there are two key designs to choose from, which corresponds to the acrylic thickness you plan on using:
  * 2.5mm (3/32")
  * 3mm (1/8")

Visually, they look very similar:

[[images/key_iso.png]]

The recommended print orientation is on its side:

[[images/key_print-orientation.png]]

### Key Acrylic

You will need:
  * (1x) 472mm x 112mm in either 2.5mm or 3mm acrylic (or corresponding inches)
  * (16x) 103.5mm x 26mm in either 2.5mm or 3mm acrylic (or corresponding inches)

You **must** chose the same thickness for both parts.

## Air Sensor

There are two types of air sensor designs:

  * Standalone
  * Integrated

Choose **standalone** if you are a high level player or wish to space the air sensors out further.  
Choose **integrated** if you want to have the smallest footprint possible, at the risk of reduced play area.

| Standalone | Integrated |
|:----------:|:----------:|
|[[images/airsensor_standalone.png]]|[[images/airsensor_integrated.png]]|

The large cutout on the bottom of the standalone sensor is designed for a clamp, so you can securely attach it to your play surface. You can also fill it with weights to ensure the sensors do not move during play.

### LED Spacing

The air sensor LED spacing is *not* arcade accurate. It was designed to provide a reasonable playing experience in a more compact space.

### Air Sensor Boards

To ease assembly, the repo contains PCBs to wire up the air sensors.

[[images/airsensor_pcbs.png]]

They are **optional!** Wiring by hand is possible, as shown below:

[[images/airsensor_wiring.jpg]]