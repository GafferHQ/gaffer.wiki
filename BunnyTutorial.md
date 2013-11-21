Wip tutorial...

# add a scenereader

first download the big buck bunny scene from this location:

http://imageengine.github.io/gaffer/resources/caches/bigBuckBunny_001.scc.gz

unzip it, start gaffer, create a scenereader node. point it at the .scc file you just unpacked,  mmb drag the scenereader node into the viewer, hit 'f' in the viewer to frame the scene.

to start with you'll see a few bounding boxes. this is by design, gaffer will only load geo when you want it to. 

# expanding and collapsing geo

click in the scene hierarchy panel, note that it has 2 entries:

* set_GRP
* chars_GRP

both have triangles next to them, implying there's more goodies inside. click on chars_GRP, and press right-arrow on your keyboard. this will expand it out, revealing a rabbit_GRP within. use your arrow keys to navigate down rabbit_GRP, right-arrow to expand, until you get to the rabbit node. move your cursor over to the 3d viewer, hit 'f', you should now see a bunny in all its meshy glory. scrub the timeline to see him go about his morning routine.

focus back on the scene hierarchy panel, and use the arrow keys to move back up to the chars_GRP and left-arrow to collapse it. the bunny will return to a bounding box. right-arrow again, there's the bunny. have a quick spin of collapsing and expanding the hierarchy, you'll find more layers of geo under the set_GRP.

as well as focusing on selected geo in the scene hierarchy panel, you can select meshes or bounding boxes in the 3d viewer and hit 'f'.

# create a camera, render setup, 2d viewer

to get the 3delight stuff underway, lets add a few nodes. add a camera node, shift select the scenereader, and add a group node. mmb drag the group node into the viewer, and expand the scene hierarchy so that you can see the camera and the bunny. 

select the camera, and adjust its transform properties so that it frames the bunny. here's some values to get you started:

* translate: 1  3   8
* rotate:    0  7  0
* scale:   1    1  1

with the group node selected, append a standardOptions node, a displays node, and a rendermanRender node, and next to the rendermanRender node add a display node. This will function as the 2d image viewer to see the render.

select the standardOptions node, expand the camera section, click the folder icon to set the path to your camera. in its default state you double click to browse the hierarchy. if you're lazy like me click the top left button which will let you toggle to a tree view, which you can browse with single clicks or your arrow keys. when you have the path /group/camera, click ok.

on the displays node, hit the + icon, and set it to interactive->beauty.

on the 3d viewer, click the panel icon in the top right, choose 'split right', then 'viewer', and mmb drag the display node into it. nearly done!

finally save your scene as 'bunnydemo.gfr', select the rendermanRender node, hit execute. you should see a grayscale render appear in the 2d viewer.

# assign a shader, a light
* plastic shader
* direct light

# reorganise the graph using groups, node names vs scene names
* geo group
* light group

# nodes to control quality
* pixesamples override
* shadingrate override

# better shaders, better lights
* architectural shader
* physical sun
* envlight2
* * apply exr, adjust samples
* light hsv controls

# specific shaders
* tree, bunny, ground

# pass splits
* prune/isolate nodes

# render stats
* matte
* cast shadow

# other stuff
* aovs?
* rgb mattes?
