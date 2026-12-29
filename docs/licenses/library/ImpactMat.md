# ImpactMat · Numerical resonance profiles

Bloodsynth uses a subset of the natural frequencies in [ImpactMat](https://huggingface.co/datasets/BumsooKim00/nisr-dataset/tree/d2983571d2cd27607cec83bd666ddc92ab1a14c9/training_dataset), by **Hyebin Cho, Bumsoo Kim and Joon Son Chung** (2026), [ImpactMat: Continuous Material Estimation for Inverse Impact Sound Rendering](https://arxiv.org/abs/2610.07061).

The published [dataset card](https://huggingface.co/datasets/BumsooKim00/nisr-dataset/blob/d2983571d2cd27607cec83bd666ddc92ab1a14c9/README.md) identifies the data license as [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The original frequency data and these adapted numerical profiles remain available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode). No endorsement by the authors or their institutions is implied. The license includes a disclaimer of warranties.

The authors credit [ObjectFolder-Real](https://objectfolder.stanford.edu/) and [ObjectFolder 2.0](https://objectfolder.stanford.edu/objectfolder2-0-download) as the origins of the geometry used by their simulations. Their mesh terms remain separate. No source meshes, voxel grids, images, three-dimensional mode shapes or recorded audio are included in this adaptation.

**Changes.** Bloodsynth reads the `freqs.npy` labels, removes low and ceiling values, rounds to tenths of a hertz, sorts, removes duplicates, omits lists with fewer than two remaining frequencies and encodes the results as Blood tables. Bloodsynth supplies its own damping, relative weights, contact excitation, material adjustments and motion. The result is a new sound design based on the authors' simulated frequencies. It does not reproduce their original acoustic simulations exactly.

To locate a source row in revision `d2983571d2cd27607cec83bd666ddc92ab1a14c9`, use `training_dataset/<number>/feat/feat_<Material>.npz`. For `object.impact-1` the material is Plastic. For suffixed variants such as `object.impact-1-glass` use the named material with initial capital.
