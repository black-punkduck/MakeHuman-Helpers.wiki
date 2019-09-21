# Blender MakeHuman Weight Plugin

Hint: this Documentation is under construction

## Creating and Exporting a Mirror Table

A mirror table should be created, when the mirroring in edit mode is finished and applied. This will be used for symmetric objects in MakeHuman only, like base mesh or proxies. The table should be saved then, best is to use the same name. The result is a text file containing all vertex numbers, the mirrored vertex number (which is the same in case of the x value equals to 0) and an 'l', 'r' or 'm' for left, right and middle position.

With a mesh object selected you can create the table.

![creating a mirror table](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/create_mirror_table1.png)

You can change the epsilon value. This is the value, which is the largest deviation to the expected vertex (Euclidean distance). Reducing this value might reduce time to evaluate the mesh, but it can happen, that not all vertices are found then.

![creating a mirror table, changing epsilon](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/create_mirror_table2.png)

Enter a name for your file. It should be similar to your object-name. This file can be used for every mesh produced by MakeHuman based on the same geometry (normally base mesh and proxies).

![creating a mirror table, export button](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/create_mirror_table3.png)

Of course, sometimes there is a possibility that it does not work. Then you get an error message.

![creating a mirror table, error message](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/create_mirror_table4.png)

----

## Assigning a Mirror Table

When a mirror table is existent, it can be assigned to a mesh. Therefore a mesh must be selected in Edit mode.

![selecting the mirror table](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/assignmirrortable1.png)

Then you have to find the table and assign it. The name will be saved in a custom property, the table is not
permanently loaded.

![loading the mirror table](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/assignmirrortable2.png)

If you want to know the name of the table, you will find it in the custom properties:

![custom properties](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/customproperty.png)

----

## Selection Using the Mirror Table

If you have a 100% symmetric mesh, Blender does not need a mirror table. But when you work on an object with no vertices added or deleted which are not 100% symmetric it can be useful. Especially when you export an even non-symmetric character from MakeHuman you can still rely on the same order of the vertices. So you can use a table, which was basically created on a 100% symmetric mesh. 

When you have a mirror table assigned to a mesh, you can select the opposite side of the mesh.
 
![mirror selection by table](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/mirrorselection1.png)

The result should be like this of course :blush:

![result of selection](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/mirrorselection2.png)

----

## Mirroring Vertex Groups

This is the main task of the tools. You changed something in the vertex groups for weighting on one side of the object and need exactly the same changes on the other side. Mostly it does not work when you re-import the character from MakeHuman. With the help of the table it now does.

Supposed you already assigned the table it is simple to execute the mirror function (either from left side to right side or the other way round)

![mirroring vertex groups](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/mirrorvertexgroup.png)

----

## Exporting Weights (Vertex Groups)

The weights are exported in the form MakeHuman uses, it is a so-called .mhw file. It is JSON based textfile.

If you assigned weights to an object, then use the export function:

![exporting weights](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/exportweights1.png)

You can enter or change parameters. For the precision of the weights: Lower values than the precision are not saved. For better readability the weights are stored in a number of columns in one line. 

![exporting weights, enter parameters](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/exportweights2.png)

To export the file press the Export MHW button.

![exporting weights, export button](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/exportweights3.png)

----

## Importing Weights (Vertex Groups)

It is possible to load the weights and assign them again to the object. This often helps, when you e.g. uses groups for weighting bones, others for smoothing, hair etc. on an object. When you normalize values (all vertex groups of a vertex sum up to 1) you can easily destroy with a vertex group for smoothing the weighting of the bones. So it is possible to load the groups again. You can even do that without destroying all others.

![importing weights](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/importweights1.png)

If you want to keep groups, deselect the replace check box. Be aware that the new group then is something like group.001 and this will of course have no effect unless the group is renamed or assigned.

![importing weights, replace](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/importweights2.png)

Import and create the weights (vertex groups) on the object by pressing the Import MHW button.

![importing weights, load](https://github.com/black-punkduck/MakeHuman-Helpers/blob/master/documentation/images/importweights3.png)
