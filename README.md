<h1 align="center">Piper Archer RC</h1>
<p align="center">A Piper Archer–inspired low-wing RC model, with a nose motor and three-wheel landing gear.</p>
<p align="center"><img src="images/assembly.png" width="800" alt="Angled CAD view of the Piper Archer RC model"></p>

The low wing and the nose wheel are what make this one look like an Archer to me. The supplied model already has the fuselage frame, wing panels, separate ailerons, tail and a nose motor. I wanted to see how the real RC gear would fit around all of that.

## The model

The STEP measures about 1,054 mm across the wings and 782 mm from the front of the model to the back of the tail. The red parts make the ailerons and tail controls easy to pick out.

![Top view of the wing, ailerons and tail](images/wing.png)

## Electronics

I laid out a 3S battery, a 40 A ESC, an ER6 receiver, a separate 5 V regulator and four servos. The two wing servos go near their ailerons. The other two sit in the fuselage for the elevator and rudder. The colours in the cutaway mark where the bodies of the parts would sit.

![Cutaway showing the electronics positions in the fuselage and wings](images/electronics.png)

## Before it flies

The existing landing gear puts the propeller hub about 83 mm above the wheel contact plane. A 10-inch prop needs about 127 mm for its radius, so the blade would reach roughly 44 mm below that plane. The gear and hardpoints need a redesign. The finished frame, balance, electronics fit and bench checks also need verification before a first flight.

## Files

| File | What’s inside |
| --- | --- |
| [Original STEP](cad/piper_archer_original.step) | The supplied model |
| [Electronics layout STEP](cad/piper_archer_electronics_layout.step) | The assembly with eight dimensioned electronics bodies added |
| [BOM](BOM.csv) | Candidate parts, quantities, reference links and what to verify |
| [Flight setup guide](FLIGHT-SETUP.md) | Gear clearance, wiring, radio setup and the preflight checklist |
| [Build journal](JOURNAL.md) | Six entries with CAD views and blank time fields |
