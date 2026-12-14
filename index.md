---
title: Axon separation notebooks
---

Where the sheaths of two fibers touch, the segmented myelin is fused and has to be split between them. These notebooks go through how [AxonDeepSeg](https://github.com/axondeepseg/axondeepseg) does it ([pull request #1016](https://github.com/axondeepseg/axondeepseg/pull/1016)), using two simulated fibers.

**The problem**

1. [](<notebooks/01 - two_axons.ipynb>): two fibers that just touch, with the old split and the new one.
2. [](<notebooks/02 - two_axons_blob.ipynb>): the same fibers, with extra myelin filling the gap at the contact.

**The algorithm**

3. [](<notebooks/03 - thickness_estimate.ipynb>): measure each fiber's myelin thickness where it touches no other fiber.
4. [](<notebooks/04 - thickness_split.ipynb>): give each myelin pixel to the fiber with the lowest distance to its axon divided by its thickness.
5. [](<notebooks/05 - curvature_regularize.ipynb>): remove what a disk of 0.8 × the thickness can't reach.
6. [](<notebooks/06 - restore_single_owner.ipynb>): give removed pieces back, unless they touch another fiber.
7. [](<notebooks/07 - fiber_boundaries.ipynb>): cut the line between the fibers in the saved mask.
