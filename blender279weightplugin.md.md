# Blender MakeHuman Weight Plugin

 Documentation under construction

## Assigning a Mirror Table

When a mirror table is existent, it can be assigned to a mesh. Therefore a mesh must be selected in Edit mode.

![selecting the mirror table](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/assignmirrortable1.png)

Then you have to find the table and assign it. The name will be saved in a custom property, the table is not
permanently loaded.

![loading the mirror table](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/assignmirrortable2.png)

If you want to know the name of the table, you will find it in the custom properties:

![custom properties](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/customproperty.png)

## Selection Using the Mirror Table

If you have a 100% symmetric mesh, Blender does not need a mirror table. But when you work on an object with no vertices added or deleted which are not 100% symmetric it can be useful. Especially when you export an even non-symmetric character from MakeHuman you can still rely on the same order of the vertices. So you can use a table, which was basically created on a 100% symmetric mesh. 

When you have a mirror table assigned to a mesh, you can select the opposite side of the mesh.
 
![mirror selection by table](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/mirrorselection1.png)

The result should be like this of course :blush:

![result of selection](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/mirrorselection2.png)
