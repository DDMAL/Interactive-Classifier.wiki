In order to use the Interactive Classifier, you must create a workflow on Rodan. This section details the steps in order to create a workflow run.

### Uploading Resources
If the resource does not yet exist, you must upload the resources you need. The Interactive Classifier requires the original page that's being classified to be used as the preview page, as well as the connected components. Training data is optional but you will probably want to have training data as well.
The preview image must be in the form of 1-Bit PNG but you can upload PNGs and TIFF files as these can be converted to the proper format in the workflow. Connected components must be in the format of GameraXML. If you do not yet have connected components, these can also be generated from a preview image. Training data is also in the format of GameraXML.

In the resource section of the project, upload resources by first clicking on the dropdown menu "Type" and selecting the resource type you need. Then click on Upload Resource(s) and select the resources you need.
If you forget to specify the resource, you can change the resource type by clicking on the new resource, clicking on the dropdown menu "Type", selecting the resource type, and clicking on save.

**Note** Sometimes you need to exit the resources page and come back in order to see the new resource.

### Creating a Workflow

#### Adding/Removing ports
Right click on the job and click on "Ports"

#### Filling ports
##### If you do not see the resource you want to insert, make sure you uploaded the resource under the correct format. See the Upload Resource section for more information.