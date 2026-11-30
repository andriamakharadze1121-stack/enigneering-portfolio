# LTspice MOSFET and RC Circuit Simulations

Supporting circuit files for [MOSFET switching, RC filters, and power converters — Week 3](../03-mosfet-switching-rc-filters-and-power-converters.pdf).

| Schematic | Circuit |
| --- | --- |
| [MOSFET inverter](schematics/mosfet-inverter.asc) | N-channel MOSFET switching circuit with a 5 V supply and 2.2 kΩ drain resistor |
| [RC low-pass filter with series capacitors](schematics/rc-low-pass-series-capacitors.asc) | 10 kΩ resistor and two 47 nF capacitors connected in series |
| [RC low-pass filter with parallel capacitors](schematics/rc-low-pass-parallel-capacitors.asc) | 10 kΩ resistor and two 47 nF capacitors connected in parallel |

Open the `.asc` files in LTspice. The MOSFET inverter references the Toshiba `T2N7002AK_G0_00` device in LTspice's contributed library (`Contrib\\Toshiba\\lvmos`); that symbol and its model must be available in your installation. The RC schematics use standard voltage-source, resistor, and capacitor symbols.

The [logs directory](logs/) contains the original simulation logs, renamed to match the schematics. These record earlier runs; the schematics have not been rerun as part of preparing this portfolio.

The [original Week 3 archive](original-week-03-circuits.zip) preserves the supplied filenames and all six original schematic and log files. The extracted copies have descriptive filenames, with their contents unchanged.
