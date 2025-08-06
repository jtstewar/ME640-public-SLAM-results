# Multi-Environment SLAM Evaluation Dataset

This dataset package accompanies the research paper on comparative SLAM performance evaluation across different environments and sensor configurations.

## Dataset Overview

This package contains SLAM trajectory results from systematic multi-run evaluations on two distinct aquatic environments:

- **Beta Waterways (WW)**: Inland waterway environment, large sky and water scene
- **Canoe River**: Narrow River environment with tall trees

Each environment was evaluated using both monocular and stereo SLAM configurations, with and without water feature masking.

## Directory Structure

```
├── beta_waterways/           # Beta waterways environment results
│   ├── monocular/
│   │   ├── unmasked/        # 5 runs without water masking
│   │   └── masked/          # 5 runs with water features masked
│   └── stereo/
│       ├── unmasked/        # 6 runs without water masking
│       └── masked/          # 5 runs with water features masked
├── canoe_river/             # Canoe river environment results
│   ├── monocular/
│   │   ├── unmasked/        # 4 successful runs without water masking
│   │   └── masked/          # 5 runs with water features masked
│   └── stereo/
│       ├── unmasked/        # 5 runs from working configuration
│       └── masked/          # 5 runs with water features masked
├── ground_truth/            # Reference trajectories for both environments
├── analysis_results/        # Statistical analysis and comparison results
└── README.md               # This file
```

## File Formats

### Trajectory Files
All trajectory files follow the TUM RGB-D dataset format:
```
timestamp tx ty tz qx qy qz qw
```
Where:
- `timestamp`: Unix timestamp in seconds
- `tx ty tz`: Translation (position) in meters
- `qx qy qz qw`: Rotation as unit quaternion

### Ground Truth Files
Ground truth trajectories follow the same TUM format and serve as reference for evaluation.

## Key Findings Summary

### Scale Preservation (Path Length Accuracy)
| Configuration | Path Length [m] | Scale Factor | Error |
|---------------|-----------------|--------------|-------|
| ** Waterways** | | | |
| Ground Truth | 624.62 | 1.000 | 0.0% |
| Mono–Unmasked | 1.49 | 0.002 | -99.8% |
| Mono–Masked | 0.67 | 0.001 | -99.9% |
| Stereo–Unmasked | 255.23 | 0.409 | -59.1% |
| Stereo–Masked | 44.56 | 0.071 | -92.9% |
| **Canoe River** | | | |
| Ground Truth | 42.51 | 1.000 | 0.0% |
| Stereo–Unmasked | 45.99 | 1.082 | +8.2% |
| Stereo–Masked | 39.31 | 0.925 | -7.5% |
| Mono–Unmasked | 1.42 | 0.034 | -96.6% |
| Mono–Masked | 3.08 | 0.072 | -92.8% |

### Pose Accuracy (APE RMSE)
| Configuration | APE RMSE [m] | Std Dev [m] | Runs |
|---------------|--------------|-------------|------|
| ** Waterways** | | | |
| Mono–Unmasked | 0.254 | 0.052 | 5 |
| Mono–Masked | 72.417 | 10.069 | 5 |
| Stereo–Unmasked | 34.748 | 2.894 | 5 |
| Stereo–Masked | 75.506 | 1.236 | 5 |
| **Canoe River** | | | |
| Mono–Unmasked | 1.186 | - | 5 |
| Mono–Masked | 5.443 | - | 5 |
| Stereo–Unmasked | 0.072 | 0.011 | 5 |
| Stereo–Masked | 0.760 | 0.037 | 5 |

## Usage

This dataset can be used for:
- SLAM algorithm benchmarking
- Multi-environment performance analysis  
- Water feature impact studies
- Stereo vs monocular SLAM comparison
- Scale drift analysis

## Evaluation Tools

The trajectories can be evaluated using standard tools such as:
- [evo](https://github.com/MichaelGrupp/evo) - Python package for trajectory evaluation
- [rpg_trajectory_evaluation](https://github.com/uzh-rpg/rpg_trajectory_evaluation) - ROS-based evaluation tools

Example evaluation command:
```bash
evo_ape tum ground_truth.txt trajectory.txt --align --correct_scale --plot
```

## Citation

If you use this dataset in your research, please cite:

```bibtex
@article{stewart2025slam,
  title={Multi-Environment SLAM Performance Evaluation: A Comparative Study},
  author={Stewart, James},
  year={2025}
}
```

## License

This dataset is released under MIT

## Contact

Through github.

