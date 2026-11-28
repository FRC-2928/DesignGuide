# Torque Wrench

Tightening the terminal screws on Kraken motors to spec.

## When you need this

We use the torque wrench almost only for one job: tightening the **power and CAN terminal screws** on **Kraken X60 and Kraken X44** motors. These screws thread into the motor's built-in Talon FX motor controller. If they're too loose, a wire can come loose or arc. If they're too tight, they strip or damage the controller. WCP and CTRE give an exact torque for each one, so we tighten them with a torque wrench instead of by feel.

**Torque** is how hard you twist a screw. WCP gives these values in newton-meters (N·m).

## Kraken terminal specs

From WCP's Kraken X60 and X44 wiring pages (the values are the same for both motors):

| Terminal | Screw | Bit | Torque |
|---|---|---|---|
| Power terminals | #6-32 x 1/4" | T10 (or IP10) | **0.9 N·m** (about 8 in-lb) |
| CAN terminals | #4-40 x 1/4" | T8 (or IP8) | **0.6 N·m** (about 5 in-lb) |

!!! warning
    Only use the 1/4" long screws that came with the motor. **DO NOT** use longer screws in either location. Use of longer screws may damage the controller.


## Steps

1. **Check the setting and units.** Make sure the wrench is set to the right value for the terminal: 0.9 N·m for power, 0.6 N·m for CAN. If it shows both N·m and in-lb, read the N·m scale.
2. **Use the right bit.** T10 for power, T8 for CAN. A bit that's too small will strip the screw head.
3. **Start the screw by hand** so it doesn't cross-thread.
4. **Tighten slowly and steadily** until the wrench clicks or slips. Stop there. Don't click it again and again, since each click adds more torque.
5. Give the wire a gentle tug to check it's held.

## Learn more

- [WCP: Kraken X60 wiring and modularity](https://docs.wcproducts.com/welcome/electronics/kraken-x60/kraken-x60-+-talonfx/overview-and-features/wiring-and-modularity.md)
- [WCP: Kraken X44 wiring and modularity](https://docs.wcproducts.com/welcome/electronics/kraken-x44/kraken-x44-+-talonfx/overview-and-features/wiring-and-modularity.md)
- [WCP: Tools](https://docs.wcproducts.com/welcome/frc-build-system/system-standards/tools), which lists WCP's preset 0.6 and 0.9 N·m torque wrenches and the T8 and T10 bits
