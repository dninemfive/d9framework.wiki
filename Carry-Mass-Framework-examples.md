```xml
<ThingDef ParentName="ApparelBase">
    <defName>Apparel_BeltOfHolding</defName>
    <label>belt of holding (demo object)</label>
    <description>A belt that magically stores your inventory at reduced mass.</description>
    <graphicData>
      <texPath>Things/Pawn/Humanlike/Apparel/ShieldBelt/ShieldBelt</texPath>
      <graphicClass>Graphic_Single</graphicClass>
    </graphicData>
    <statBases>
      <Mass>3</Mass>
      <Flammability>0.4</Flammability>
      <EquipDelay>2</EquipDelay>
      
      <!--
        An item with the InventoryMassReductionOffset stat will increase
        the InventoryMassReduction stat of the Pawn wearing the item.
        
        This could be used for e.g. backpacks that when being worn make 
        it easier to carry a larger inventory.
      -->
      <InventoryMassReductionOffset>0.4</InventoryMassReductionOffset>
    </statBases>
    <thingCategories>
      <li>ApparelArmor</li>
    </thingCategories>
    <apparel>
      <bodyPartGroups>
        <li>Waist</li>
      </bodyPartGroups>
      <layers>
        <li>Belt</li>
      </layers>
      <tags>
        <li>BeltDefense</li>
      </tags>
    </apparel>
  </ThingDef>
```