Welcome to the CogAlg wiki!

Most of the programming is currently done by Khanh Nguyen, according to the principles introduced in README.
I edit and paste his updates here for an overview, but his repository is best for running code.
The code is divided into three self-contained folders:

**line_1D_alg**: 
- **line_POC()** is 1st-level core algorithm, to demonstrate basic principles. It works but is not effective for recognition and prediction in our 4D space-time. 

**frame_2D alg**: will process still images, currently a work in progress: 

- **frame_blobs()** defines initial g_blobs: contiguous areas of same-sign deviation of maximal gradient per pixel.
  This is clustering / segmentation within an image, the code is functional.

- **intra_blob** folder: conditional recursively extended search within each blob, defining sub-blobs:
  - **intra_blob_root()** evaluates and calls different branches in each layer of recursion:
  - **angle_blobs()** defines sub- a_blobs: areas of same-sign deviation of difference between angles of adjacent gradients
  - **inc_deriv()** defines sub- hg_blobs: areas of same-sign deviation of incremental-derivation gradients 
  - **inc_range()** defines sub- rng_blobs: areas of same-sign deviation of incremental-range gradients
  - **comp_Py_():** a draft for comparison between consecutive Ps (horizontal slices) in blob segments

- **inter_blob**: 
  - higher levels of 2D alg, will compare between blobs within image, forming higher-composition blobs. 
  There is no code yet. 

**video_3D_alg:** 
  - **video_draft()** is a 3D extension of outdated frame_blobs. Eventually, it will extend all of 2D alg with time dimension. This version will hopefully be fully recursive and effective in real world.