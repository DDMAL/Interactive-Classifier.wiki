In order to use the Interactive Classifier, you must create a workflow on Rodan. This section details the steps to create a workflow run.

### Uploading Resources
If the resource does not yet exist, you must upload the resources you need. The Interactive Classifier requires the original page that's being classified to be used as the preview page, as well as the connected components. Training data is optional but you will probably want to have training data as well. You can also add Feature Selection.
The preview image must be in the form of 1-Bit PNG but you can upload PNGs and TIFF files as these can be converted to the proper format in the workflow. Connected components must be in the format of GameraXML. If you do not yet have connected components, these can also be generated from a preview image. Training data and Feature Selection are also in the format of GameraXML.

In the resource section of the project, upload resources by first clicking on the dropdown menu "Type" and selecting the resource type you need. Then click on Upload Resource(s) and select the resources you need.
If you forget to specify the resource, you can change the resource type by clicking on the new resource, clicking on the dropdown menu "Type", selecting the resource type, and clicking on save.

**Note** Sometimes you need to exit the resources page and come back in order to see the new resource.

### Creating a Workflow
In the Workflows window, click on Create new Workflow. You can click on the workflow to give the workflow a name. To edit the workflow, click on the "Edit" button or double click on the job.

A basic Interactive Classifier workflow looks something like this:
#### TODO: There will be an image here

Once you are in the editing mode, you can add jobs by either right clicking the grid and clicking on "Add Job" or by clicking on the "Workflow" button at the top left of the page and selecting "Add Job".

Find the Interactive Classifier and click on the "Add" button or double click on it to add it to the workflow. To find the Interactive Classifier faster, click on the "Interactive" category twice to put interactive jobs at the top.

If you have all the resources required in the correct formats, (GameraXML connected components, 1-Bit preview image and (optional) GameraXML training data.) then you can simply fill the ports as detailed in the next section. If not, depending on the resources you uploaded you will have to add more jobs.

#### Preview Images
TIFF- You'll need to add two jobs: "PNG (RBG)" (under "PIL - Conversion") and "Convert to one-bit (black and white PNG)" (under "Gamera - Image Conversion").

PNG- You'll need to add the job "Convert to one-bit (black and white PNG)" (under "Gamera - Image Conversion").

#### Connected components
If you need to generate connected components, you'll need to add "CC Analysis" (under Gamera - Classification).
If the image you want to segment still has staff lines, you'll also need to add a job to remove the staff lines.

#### Filling ports
There are two ways to fill ports. You can double click on a red port, then double click on the resource you want to insert into the port.
You can also connect the output port of another job to the input port of the current job. This is done by clicking and dragging the green output port of one job to the red input port of another.

** TODO ** There will be a gif here

##### If you do not see the resource you want to insert, make sure you uploaded the resource under the correct format. See the Uploading Resources section for more information.

#### Adding/Removing ports
Right click on the job and click on "Ports." The input ports you can add/remove are Training Data and Feature selection.
** Make sure you the number of ports you add/remove fall in the range of the Min and Max values listed in the window. **