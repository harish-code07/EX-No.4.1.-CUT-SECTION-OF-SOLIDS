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


Step 2: Add the mounting holes with Circle
In the same sketch, use Center Diameter Circle to draw a Ø12 hole at the centre of each R15 end, concentric with the arcs. Click Finish Sketch.


Step 3: Make the base with Extrude
Use Extrude on the oval profile (not the holes) by 10 mm. Choose New Body.


Step 4: Raise the boss with Circle and Extrude
Use Create Sketch on the top face of the base. Draw a Center Diameter Circle of Ø50 at the origin and click Finish Sketch. Then use Extrude by 18 mm with Join, so the total height is 28.

Step 5: Drill the bore with Circle and Extrude Cut
Use Create Sketch on the top face of the boss and draw a Ø20 Center Diameter Circle at the centre. Click Finish Sketch, then use Extrude with the Cut operation and All as the extent, so it goes right through the base.

Step 6: Cut the counterbore with Circle and Extrude Cut
Use Create Sketch on the top face of the boss again and draw a Ø30 Center Diameter Circle. Click Finish Sketch, then use Extrude with Cut by 6 mm. This gives the stepped recess at the top.

Step 7: Drill the side hole with Offset Plane, Circle and Extrude Cut
Use Offset Plane or sketch on the Front plane. Draw a Ø6 Center Diameter Circle about 12 mm below the top of the boss, on the centreline. Click Finish Sketch, then use Extrude with Cut, pushing from the outside of the boss in until it meets the bore.

Step 8: Draft the views
After finishing the model, switch to Drawing mode (Design > Drawing > From Design) and create a drawing with ISO standard, mm units and A3 sheet size. Place the front, side, top and isometric views and add the dimensions.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198825351-b514a4e7-06af-4ee0-8197-e8267749f8a8.png)

## OUTPUT:
[EXP 4.1 DRAWING.pdf](https://github.com/user-attachments/files/35579482/EXP.4.1.DRAWING.pdf)


## RESULT:

Thus, the cut section for solid model is created.

