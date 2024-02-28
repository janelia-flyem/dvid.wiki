In this page, we'll look at how our FlyEM team does larger-scale ingestion of data. With anything more than small image volumes (say > 50 Gigavoxels), we highly recommend using scripts to reformat your data into blocks or cubes, and then directly POST them into DVID. For segmentation, we pre-process image data on our cluster and the POST using low-level `labelmap` data type endpoints.

### Grayscale


### Segmentation

#### Voxel blocks

#### Label Indices

#### Mapping