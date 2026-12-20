# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 03/11/2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Autodesk Fusion 360, create a new design and set the units to millimetres.
2. Select the XY Plane and create a sketch. Draw a Center-to-Center Slot with the two centers 300 mm apart and the overall width 120 mm (R60 ends). Place the midpoint of the slot at the origin.

<img width="293" height="440" alt="Screenshot 2026-12-06 222030" src="https://github.com/user-attachments/assets/f8d3e60b-c310-4abb-8e6b-2d925afed07a" />

3. Draw a circle of 40 mm diameter at each end center of the slot, and use Sketch Dimension to confirm the 300 mm distance between them.
4.  Finish the sketch and use the Extrude command on the slot profile (leaving the two circles out) to give a thickness of 30 mm. This forms the base plate with the two lugs.

<img width="237" height="137" alt="Screenshot 2026-12-06 222121" src="https://github.com/user-attachments/assets/ab7ec20d-c1e6-4df8-a16a-53f6a3ac7747" />

5. Select the Front Plane (XZ) and create a new sketch. Draw a semicircle of R110 with its center at the origin and close it with a straight line along the base.
6. Finish the sketch and use the Extrude command with the Symmetric option to give a total distance of 150 mm. Set the operation to Join to form the arch.
7. Select the front face of the arch and create a new sketch. Draw a rectangle 110 mm wide and 60 mm high, starting from the base line and centred on the arch.
8. Finish the sketch and use the Extrude Cut command (Through All) to remove the notch below the arch.

<img width="248" height="382" alt="Screenshot 2026-12-06 222108" src="https://github.com/user-attachments/assets/04c914e6-73dd-48a7-9388-271568404fef" />

9. Select the flat top face inside the notch and create a new sketch. Draw a circle of 20 mm diameter at the center of the face.
10. Use the Extrude Cut command (Through All, upward) to make the 20 mm hole through the top of the arch.
11. Rotate the model and check that both 40 mm lug holes pass fully through the plate and are 300 mm apart.
12. Apply the Fillet tool wherever necessary, and check that the base plate and arch are properly joined as a single body.

<img width="350" height="437" alt="Screenshot 2026-12-07 155611" src="https://github.com/user-attachments/assets/ac051ab2-0b7d-411a-b454-9658dff55d92" />

13. Select Inspect > Measure to check all dimensions (420, 300, 150, 110, 60, R60, R110, Ø40, Ø20).
14. Use the Appearance option to give the model a metallic finish.
15. Save the design as EX 3.2 and capture screenshots of the sketches and the final model.

## SKETCHES:

<img width="1125" height="685" alt="Screenshot 2026-12-07 160338" src="https://github.com/user-attachments/assets/11ce181d-5e44-486e-a841-0258534c8e53" />

## OUTPUT:

<img width="891" height="625" alt="image" src="https://github.com/user-attachments/assets/311cb263-fb4e-47c6-9823-fef402e7beeb" />

## RESULT:
Thus, 3D model is created from orthographic projection.



