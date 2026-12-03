# Missing large-file artifacts

The source ZIP contains Git LFS pointers, not the corresponding binary/text payloads:

| Expected path | Availability |
| --- | --- |
| `physical_design_gpdk045/results/gds/aes_top_final_10ns.gds` | LFS pointer only |
| `physical_design_gpdk045/results/def/aes_top_final_10ns.def` | LFS pointer only |
| `physical_design_gpdk045/results/spef/aes_top_final_10ns.spef` | LFS pointer only |

The original pointers, including object IDs and expected sizes, are in `source-manifest.json`. These paths are deliberately absent from the packaged results directory so a layout viewer or extractor cannot mistake a pointer for a real artifact.

Recover the files from the original working directory or the original Git remote's LFS store. `git lfs pull` in a new portfolio repository cannot recover objects that were never uploaded to that remote. Match recovered files against the SHA-256 object IDs in the manifest before adding them.

The preserved `.gitattributes` already specifies LFS handling for these extensions. Once real payloads are recovered, install/configure Git LFS and add them at their original paths. The source scripts also describe how to regenerate exports from the original Innovus checkpoint; that checkpoint is not included here.

SDF export is mentioned in the CV but no SDF file is present in the archive. No SDF artifact is claimed for this distribution.
