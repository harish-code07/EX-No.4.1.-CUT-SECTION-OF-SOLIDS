# EX No.4.1. CUT SECTION OF SOLIDS
## DATE: 28.11.26

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Step 1: Create Sketch for the oval base
Click Create Sketch on the XY (top) plane. Use Center Diameter Circle to draw R15 (Ø30) circles at 35 mm left and right of the origin. Draw a Ø50 circle at the origin. Join the circles with Line and add Constrain > Tangent at each joint. Then use Trim to remove the inner arcs and Sketch Dimension (press D) to lock the sizes.
<img width="1492" height="567" alt="WhatsApp Image 2026-11-30 at 1 41 31 PM" src="https://github.com/user-attachments/assets/1789bb11-f11f-4e8e-9ada-203758418d4f" />
<img width="1222" height="636" alt="WhatsApp Image 2026-11-30 at 1 41 32 PM" src="https://github.com/user-attachments/assets/a876947e-efb1-4241-973e-7bd44824fc66" />



Step 2: Add the mounting holes with Circle
In the same sketch, use Center Diameter Circle to draw a Ø12 hole at the centre of each R15 end, concentric with the arcs. Click Finish Sketch.


Step 3: Make the base with Extrude
Use Extrude on the oval profile (not the holes) by 10 mm. Choose New Body.


Step 4: Raise the boss with Circle and Extrude
Use Create Sketch on the top face of the base. Draw a Center Diameter Circle of Ø50 at the origin and click Finish Sketch. Then use Extrude by 18 mm with Join, so the total height is 28.

Step 5: Drill the bore with Circle and Extrude Cut
Use Create Sketch on the top face of the boss and draw a Ø20 Center Diameter Circle at the centre. Click Finish Sketch, then use Extrude with the Cut operation and All as the extent, so it goes right through the base.
<img width="1475" height="667" alt="WhatsApp Image 2026-11-30 at 1 41 32 PM (1)" src="https://github.com/user-attachments/assets/44e123f3-a750-4386-8e9a-f2d59262e599" />


Step 6: Cut the counterbore with Circle and Extrude Cut
Use Create Sketch on the top face of the boss again and draw a Ø30 Center Diameter Circle. Click Finish Sketch, then use Extrude with Cut by 6 mm. This gives the stepped recess at the top.

Step 7: Drill the side hole with Offset Plane, Circle and Extrude Cut
Use Offset Plane or sketch on the Front plane. Draw a Ø6 Center Diameter Circle about 12 mm below the top of the boss, on the centreline. Click Finish Sketch, then use Extrude with Cut, pushing from the outside of the boss in until it meets the bore.
<img width="1448" height="680" alt="WhatsApp Image 2026-11-30 at 1 41 32 PM (2)" src="https://github.com/user-attachments/assets/832b63b0-b5d4-4484-97fc-963c500c4935" />


Step 8: Draft the views
After finishing the model, switch to Drawing mode (Design > Drawing > From Design) and create a drawing with ISO standard, mm units and A3 sheet size. Place the front, side, top and isometric views and add the dimensions.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198825351-b514a4e7-06af-4ee0-8197-e8267749f8a8.png)

## OUTPUT:
<img width="1162" height="813" alt="image" src="https://github.com/user-attachments/assets/607ef3c9-2dd0-40e4-a577-d2748572d1e7" />


## RESULT:

Thus, the cut section for solid model is created.

