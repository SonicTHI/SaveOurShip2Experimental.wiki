Generally 0.75 `DecompressionResistance` is added to armors and 0.25 and to helmets which also have `HypoxiaResistance` set to 1 for immunity.

Full space suits and jetpack capable armors have a `VacuumSpeedMultiplier` of 4.

### Apparels:
```xml
<ThingDef>
  <!-- Rest of the xml -->
  <equippedStatOffsets>
    <HypoxiaResistance>0.5</HypoxiaResistance> <!-- 1 for immunity  -->
    <DecompressionResistance>0.25</DecompressionResistance> <!-- 1 for immunity  -->
    <VacuumSpeedMultiplier>2</VacuumSpeedMultiplier> <!-- 4 for same move speed as on land-->
  </equippedStatOffsets>
  <comps>
    <li>
      <compClass>SaveOurShip2.Comp_EVA</compClass> <!-- Display "EVA Capable" in apparel description -->
    </li>
  </comps>
</ThingDef>
```

### Pawns:
```xml
<ThingDef>
  <!-- Rest of the xml -->
  <statBases>
    <HypoxiaResistance>0.75</HypoxiaResistance> <!-- 1 for immunity  -->
    <DecompressionResistance>0.9</DecompressionResistance> <!-- 1 for immunity  -->
    <VacuumSpeedMultiplier>5</VacuumSpeedMultiplier> <!-- 4 for same move speed as on land-->
  </statBases>
</ThingDef>
```

### Buildings:
```xml
<ThingDef>
  <!-- Rest of the xml -->
  <statBases>
    <HypoxiaResistanceOffset>0.5</HypoxiaResistanceOffset> <!-- 1 for immunity  -->
    <DecompressionResistanceOffset>0.6</DecompressionResistanceOffset> <!-- 1 for immunity  -->
  </statBases>
</ThingDef>
```