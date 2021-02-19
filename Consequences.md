## Types

> **GiveXP**  
> Gives the captive XP
  
> **GiveGold**  
> Gives the captive Gold

> **GiveCaptorGold**  
> Gives the captor Gold

**WORK IN PROGRESS**

## XSD
```xml
<xs:restriction base="Consequence">
	<xs:enumeration value="GiveXP"/>
	<xs:enumeration value="GiveGold"/>
	<xs:enumeration value="GiveCaptorGold"/>
	<xs:enumeration value="ChangeProstitutionLevel"/>
	<xs:enumeration value="ChangeSlaveryLevel"/>
	<xs:enumeration value="AddProstitutionFlag"/>
	<xs:enumeration value="RemoveProstitutionFlag"/>
	<xs:enumeration value="AddSlaveryFlag"/>
	<xs:enumeration value="RemoveSlaveryFlag"/>
	<xs:enumeration value="ChangeMorale"/>
	<xs:enumeration value="ChangeRenown"/>
	<xs:enumeration value="ChangeCaptorRenown"/>
	<xs:enumeration value="ChangeHealth"/>
	<xs:enumeration value="ChangeRelation"/>
	<xs:enumeration value="ChangeTrait"/>
	<xs:enumeration value="ChangeCaptorTrait"/>
	<xs:enumeration value="ChangeSkill"/>
	<xs:enumeration value="ChangeCaptorSkill"/>
	<xs:enumeration value="ImpregnationRisk"/>
	<xs:enumeration value="ImpregnationHero"/>
	<xs:enumeration value="ImpregnationByPlayer"/>
	<xs:enumeration value="CaptorLeaveSpouse"/>
	<xs:enumeration value="CaptiveLeaveSpouse"/>
	<xs:enumeration value="CaptiveMarryCaptor"/>
	<xs:enumeration value="ChangeGold" />
	<xs:enumeration value="ChangeCaptorGold" />
	<xs:enumeration value="AttemptEscape"/>
	<xs:enumeration value="Escape"/>
	<xs:enumeration value="Leave"/>
	<xs:enumeration value="Continue"/>
	<xs:enumeration value="EmptyIcon" />
	<xs:enumeration value="Wait" />
	<xs:enumeration value="BribeAndEscape" />
	<xs:enumeration value="Submenu" />
	<xs:enumeration value="RansomAndBribe" />
	<xs:enumeration value="Trade" />
	<xs:enumeration value="SoldToCaravan"/>
	<xs:enumeration value="SoldToSettlement"/>
	<xs:enumeration value="SoldToLordParty"/>
	<xs:enumeration value="SoldToNotable"/>
	<xs:enumeration value="GainRandomPrisoners"/>
	<xs:enumeration value="RebelPrisoners"/>
	<xs:enumeration value="HuntPrisoners"/>
	<xs:enumeration value="StartBattle"/>
	<xs:enumeration value="ReleaseRandomPrisoners"/>
	<xs:enumeration value="ReleaseAllPrisoners"/>
	<xs:enumeration value="KillRandomPrisoners"/>
	<xs:enumeration value="KillAllPrisoners"/>
	<xs:enumeration value="KillPrisoner"/>
	<xs:enumeration value="KillCaptor"/>
	<xs:enumeration value="WoundRandomPrisoners"/>
	<xs:enumeration value="WoundAllPrisoners"/>
	<xs:enumeration value="WoundPrisoner"/>
	<xs:enumeration value="WoundCaptor"/>
	<xs:enumeration value="JoinCaptor"/>
	<xs:enumeration value="MakeHeroCompanion" />
	<xs:enumeration value="Strip"/>
	<xs:enumeration value="StripHero"/>
	<xs:enumeration value="StripPlayer"/>
	<xs:enumeration value="PlayerIsNotBusy"/>
	<xs:enumeration value="PlayerAllowedCompanion"/>
	<xs:enumeration value="InformationMessage"/>
	<xs:enumeration value="NoMessages"/>
</xs:restriction>
```