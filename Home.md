Welcome to the CogAlg wiki!

Most of the programming is currently done by [Khanh Nguyen] (https://github.com/khanh93vn/CogAlg), according to the principles introduced in README. I edit and paste his updates here for an overview, but his repository is best for running code. The code is divided into three self-contained folders:

**line_1D_alg:**

[line_POC()] (https://github.com/boris-kz/CogAlg/blob/master/line_1D_alg/line_POC.py) is 1st-level core algorithm, to demonstrate basic principles. It works but is not effective for recognition and prediction in our 4D space-time.

**frame_2D alg:** currently a work-in-progress, will process still images:

- [frame_blobs()] (https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/frame_blobs.py) defines initial g_blobs: contiguous areas of same-sign deviation of maximal gradient per pixel. This is clustering / segmentation within an image, the code is functional.

- [intra_blob] (https://github.com/boris-kz/CogAlg/tree/master/frame_2D_alg/intra_blob_reprocessing) folder: conditional recursively extended search within each blob, defining sub-blobs:

  - [intra_blob_root()] (https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/intra_blob_reprocessing/intra_blob_draft.py) evaluates and calls different branches in each layer of recursion:
  - [angle_blobs()] (https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/intra_blob_reprocessing/angle_blobs.py) defines sub- a_blobs: contiguous areas of same-sign deviation of difference between angles of adjacent gradients
  - [inc_deriv()] (https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/intra_blob_reprocessing/inc_deriv.py) defines hg_blobs: area of same-sign deviation of higher-derivation gradients
  - [inc_range()] (https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/intra_blob_reprocessing/inc_range.py) defines rng_blobs: area of same-sign deviation of greater-range gradients
  - [comp_Py_()] (https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/intra_blob_reprocessing/comp_Py_.py): a draft for comparison between consecutive Ps: horizontal slices of blob segments. This will be similar to higher levels of 1D alg.

- inter_blob:

  higher levels of 2D alg will compare between blobs within image, forming increasingly higher-composition blobs. There is no code on that yet.
  
**video_3D_alg:**

[video_draft()] (https://github.com/boris-kz/CogAlg/blob/master/video_3D_alg/video_draft.py) is a 3D extension of outdated frame_blobs. Eventually, it will extend all of 2D alg with time dimension. This version will hopefully be fully recursive and effective in real world.