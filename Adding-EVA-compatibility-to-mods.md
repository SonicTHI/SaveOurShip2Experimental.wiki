Generally 0.75 `DecompressionResistance` is added to armors and 0.25 and to helmets which also have `HypoxiaResistance` set to 1 for immunity.

Full space suits and jetpack capable armors have a `VacuumSpeedMultiplier` of 4.

### Apparels:
```xml
<ThingDef>
  <!-- Rest of the xml -->
  <equippedStatOffsets>
    <HypoxiaResistance MayRequire="kentington.saveourship2">0.5</HypoxiaResistance> <!-- 1 for immunity  -->
    <DecompressionResistance MayRequire="kentington.saveourship2">0.25</DecompressionResistance> <!-- 1 for immunity  -->
    <VacuumSpeedMultiplier MayRequire="kentington.saveourship2">2</VacuumSpeedMultiplier> <!-- 4 for same move speed as on land-->
  </equippedStatOffsets>
  <comps>
    <li MayRequire="kentington.saveourship2">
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
    <HypoxiaResistance MayRequire="kentington.saveourship2">0.75</HypoxiaResistance> <!-- 1 for immunity  -->
    <DecompressionResistance MayRequire="kentington.saveourship2">0.9</DecompressionResistance> <!-- 1 for immunity  -->
    <VacuumSpeedMultiplier MayRequire="kentington.saveourship2">5</VacuumSpeedMultiplier> <!-- 4 for same move speed as on land-->
  </statBases>
</ThingDef>
```

### Buildings (that contain pawns):
```xml
<ThingDef>
  <!-- Rest of the xml -->
  <statBases>
    <HypoxiaResistanceOffset MayRequire="kentington.saveourship2">0.5</HypoxiaResistanceOffset> <!-- 1 for immunity  -->
    <DecompressionResistanceOffset MayRequire="kentington.saveourship2">0.6</DecompressionResistanceOffset> <!-- 1 for immunity  -->
  </statBases>
</ThingDef>
```