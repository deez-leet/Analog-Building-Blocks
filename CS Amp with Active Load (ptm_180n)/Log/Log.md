10/12/2026

![Iteration1DC](../Attachments/Iteration1DC.png)

- Gain was around 8.9 and Gain Product Bandwidth was around 527.859 MHz which is extremely high, regardless the requirement was satisfied. 
- But the power budget was crossed and it was attributed to the error in the current mirror. Mismatch in the current mirror should be reduced. Longer channel lengths can reduce this mismatch.

13/12/2026
- Change of design specifications.
- 1st iteration: Sizing was PMOS Load was wrong (It was accidentally sized using NMOS LUT). Due to this, PMOS was operating in triode region.
- 2nd iteration: After sizing the PMOS properly, All requirements except for swing were satisfied. Output swing on positive side was poor due to higher |Vov| of PMOS. Also, the current in the main branch was higher than expected, but the power budget was not crossed.
- 3rd iteration: Only the sizing for PMOS diode connected load was changed such that it generated the required VGS for the PMOS Load. The sizing was back calculated using LUTs, i.e., The VGS required was used to calculate the gm/Id required which in turn provided the sizing. 
