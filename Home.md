Welcome to the CogAlg wiki!

Most of the programming is currently done by [Khanh Nguyen](https://github.com/khanh93vn/CogAlg), according to the principles introduced in README. I edit and paste his updates here for an overview, but his repository is best for running code. The code is divided into three self-contained folders:

**line_1D_alg:**

- [line_POC()](https://github.com/boris-kz/CogAlg/blob/master/line_1D_alg/line_POC.py) is 1st-level core algorithm, to demonstrate basic principles. It works but is not effective for recognition and prediction in our 4D space-time.

**frame_2D alg:** currently a work-in-progress, will process still images:

- [frame_blobs()](https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/frame_blobs.py) defines initial blobs: contiguous areas of same-sign deviation of gradient per pixel. This is basic clustering / segmentation within an image, but resulting blobs also contain comparison-derived parameters for future inter-blob comparison. This code is functional.

- [intra_blob_debug](https://github.com/boris-kz/CogAlg/tree/master/frame_2D_alg/intra_blob_debug): conditional recursively extended search within selected blobs and then sub_blobs, which converts them into master blob and respective sub-blobs:

  - [generic_branch()](https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/generic_branch.py) is called by intra_blob to perform branch-specific extended comparison and form corresponding master blob. Each layer of intra-blob may call four types of deeper comparison branches:
  - [comp_angle()](https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/comp_angle.py) computes and compares angle of gradient, to define sub- ang_blobs: contiguous areas of same-sign deviation of difference between angles of adjacent gradients
  - [comp_deriv()](https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/comp_deriv.py) compares gradient to define der_blobs: contiguous areas of same-sign deviation of higher-derivation gradients
  - [comp_range()](https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/comp_range.py) compares input parameter to define rng_blobs: contiguous areas of same-sign deviation of incrementally-greater-range gradients
  - [comp_P_draft()](https://github.com/boris-kz/CogAlg/blob/master/frame_2D_alg/comp_P_draft.py): a draft for comparison between vertically consecutive Ps: horizontal slices of blob segments. This will be similar to higher levels of 1D alg.

- inter_blob:

  higher levels of 2D alg will compare between blobs within image, forming increasingly higher-composition blobs. There is no code on that yet.
  
**video_3D_alg:**

- [video_draft()](https://github.com/boris-kz/CogAlg/blob/master/video_3D_alg/video_draft.py) is a 3D extension of outdated frame_blobs. Eventually, it will extend all of 2D alg with time dimension. This version will hopefully be fully recursive and effective in real world.