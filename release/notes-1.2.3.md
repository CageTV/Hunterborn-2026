Hunterborn 2026 1.2.3. Install over 1.2.2. Needs the original Hunterborn (Nexus 7900), SkyUI, SKSE and SKSE Menu Framework 3.

Fixed in 1.2.3:
- Merchants without hunting knives. "Knives at merchants" stocked the merchants only at the moment the setting was changed, so a save where it was already set, but whose merchants had never been stocked (or had lost their stock), stayed without knives. On every game load, if the setting is above None and Lucan in Riverwood holds no hunting knife, the merchants are now restocked once. Only the DLL changed (both builds).
