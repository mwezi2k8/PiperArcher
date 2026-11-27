# Piper Archer RC — Flight setup

This guide covers a proposed manual RC setup for the supplied 1.05 m wingspan model. The original geometry gives the overall shape and component positions. Final mounts, control linkages, airframe strength, balance and electrical loads need to be checked on the assembled model.

## 1. Resolve the prop clearance

| Item | CAD estimate |
| --- | ---: |
| Nose prop hub above the wheel contact plane | 83 mm |
| Radius of a 10-inch prop | 127 mm |
| Static blade clearance with the gear shown | −44 mm |

I estimated the plane from the three wheel-centre locations and the roughly 14.9 mm wheel radius. The prop nearly spans 254 mm in the supplied geometry. The calculation compares the lowest point of a full sweep to the wheel contact plane, so it catches a strike even if the saved model shows the blades sideways.

The landing gear and attachment points need redesign before using the listed 10×5E prop. Raising the static hub clearance by 44 mm would only bring the tip to the ground line. Allow additional clearance for gear deflection, uneven ground and pitch changes. If you change the prop diameter instead, check the new motor and prop pairing for thrust, current and RPM. Confirm clearance through a full revolution with the battery disconnected.

![Original side view used to check the propeller and gear geometry](images/gear-side.png)

## 2. Check the parts against the frame

- Match the X2216 V3 motor to a reinforced firewall and check its adapter, cowl clearance and fastener depth. The original nose motor body is about Ø27.7 × 27 mm. The selected motor’s listed body length is 34 mm, so allow for the extra length, shaft adapter and wires. [SunnySky specifications](https://sunnyskyusa.com/products/sunnysky-x2216)
- Use a battery tray that allows fore-aft adjustment and secures the pack in all directions. The illustrated battery location is a starting point for fit. Establish a CG target for this particular wing and tail based on a stability review. Check the finished model at its measured all-up mass. A full-size Archer manual or an unrelated foam model’s CG value won’t establish a target for this build.
- Check the wing spar and joiner, tail mounts, hinges and load paths into the landing gear and firewall. Confirm the construction method and the strength of those parts before flight. The published motor sizing example covers a 900 g training airplane on 3S. Treat that as a manufacturer sizing reference and reassess the power setup if the finished model is heavier. [SunnySky specifications](https://sunnyskyusa.com/products/sunnysky-x2216)
- In the cutaway, blue is the battery, orange is the ESC, yellow is the UBEC, green is the receiver and purple marks the servos. Leave additional space for plugs, cooling, servo arms and control rods. Route the receiver antennas clear of metal, carbon and power wiring. [ER6 manufacturer specifications](https://radiomasterrc.com/collections/newest-product/products/er6-2-4ghz-elrs-pwm-receiver)

![Cutaway view of the proposed electronics locations](images/electronics.png)

## 3. Wire and set up the radio

| Connection | Setup |
| --- | --- |
| 3S LiPo to power harness | Feed the ESC and UBEC inputs in parallel with correctly rated connectors and common ground |
| ESC to motor | Connect all three motor phase wires and verify direction with the prop removed |
| UBEC to 5 V harness | Set and meter the UBEC at 5 V before connecting anything, then power the four servos and receiver from the regulated harness |
| ESC to receiver | Connect PWM signal and ground, with the ESC receiver lead’s positive wire isolated so its built-in BEC stays off the 5 V rail |
| Receiver to controls | Use separate PWM outputs for left and right ailerons, elevator and rudder, plus one for throttle |

Set both wing servos to respond to the aileron stick, using transmitter mixing and receiver output mapping as needed. Use the receiver’s standard servo PWM mode for the analog Hitec servos. With the prop off, confirm right roll gives right aileron up and left down, up elevator gives elevator trailing edge up, and right rudder gives rudder trailing edge right. Set throttle cut and a loss-of-link failsafe that commands motor off, then test both with the prop removed. Use an appropriate regulated distribution harness and verify its voltage under simultaneous servo movement. [ESC manual](https://www.hobbywing.com/en/uploads/file/20250930/64b726be7a56c9f415385f77683cdc46.pdf) · [Servo specifications](https://hitecrcd.com/hs-65mg-metal-gear-analog-micro-servo/) · [ExpressLRS PWM setup](https://www.expresslrs.org/hardware/pwm-receivers/)

## 4. Record the bench checks

| Check | Measured result |
| --- | --- |
| All-up mass with battery | ___ g |
| CG target and reference point | ___ mm from ___ |
| Measured CG with battery secured | ___ mm from ___ |
| Minimum prop tip clearance through its sweep | ___ mm |
| Maximum current and power for the selected motor, prop and fresh 3S pack | ___ A / ___ W |
| Regulated voltage with controls moving | ___ V |
| Control directions, throttle cut, loss of link and range test | ___ |

Once gear and structural checks pass, verify the propulsion setup with a securely restrained airframe or suitable thrust stand and an inline wattmeter. Keep people out of the propeller arc and compare the readings against the actual motor, ESC, battery and prop limits. Use the tested setup for the first flight at a clear flying site with an experienced RC pilot. [APC propeller limits](https://www.apcprop.com/wp-content/uploads/2022/03/APC-Propeller-RPM-Limits-rev5.pdf) · [BMFA model checks](https://handbook.bmfa.org/13-general-model-safety)
