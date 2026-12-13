# Storm Shield

**Can a large offshore wind farm weaken a hurricane before it hits the coast?** In our simulations, yes: turbines add drag to the ocean surface, and that drag drains the storm's wind faster than the warm ocean can resupply it. We are now testing whether this holds in real storms.

![Concept: a hurricane weakens as it crosses an offshore turbine array](concept.png)

## The result so far
More drag gives a steadily weaker storm. A Category 5 storm drops to Category 1–2 at drag levels a dense array could supply.

![Peak wind falls smoothly as surface drag is added](dose_response.png)

- **Fast:** winds drop about 15 m/s within 6 hours of reaching the array.
- **Consistent:** all 10 simulation runs agree in every case tested.
- **Matches theory:** the curve follows the textbook limit on hurricane strength, which depends on surface drag.

*Caveat: these are idealized 2D storm simulations. Real turbines shut down near 25 m/s, and real storms are 3D and moving. Testing that comes next.*

## Where this is going
**Today's wind turbines weren't built for this.** They're designed to generate power, and they shut down in storms to protect themselves, right when drag matters most. Any effect they have on a hurricane is a side effect.

**We're building the technology that is.** Our simulations tell us exactly what a storm-defense device has to do: how much drag, at what height, over what area, and in what winds. Once the simulations are done, we design a new device from scratch around those requirements:
- **Works at full hurricane strength,** instead of shutting down at 25 m/s
- **Mobile:** placed in the storm's forecast path days ahead, or moving with the storm, instead of fixed in one spot
- **Purpose-built for drag:** simpler, cheaper, and faster to build and deploy than a power-generating turbine

The goal is a deployable hurricane defense system, not a wind farm.

## What's next
| Step | Status |
|---|---|
| 1. Reproduce Hurricane Katrina (2005) in a full 3D weather model | In progress |
| 2. Add a real turbine array to that storm | First run underway |
| 3. Measure the change in storm surge | Planned |
| 4. Repeat on other storms | Planned |
| 5. Test mobile arrays: placed in the forecast path, or moving with the storm | Planned |
| 6. Design and build a storm-rated, mobile drag device | Planned |

Pass/fail criteria are set before each test, and negative results get published too.

## Contact
Independent researcher, Fremont, CA. Looking for collaborators in hurricane modeling and wind energy: open an issue here.
