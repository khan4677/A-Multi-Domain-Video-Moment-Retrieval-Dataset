# Multi-Domain Video Moment Retrieval Dataset

## Overview

This repository presents a multi-domain video moment retrieval dataset. Video moment retrieval aims to locate specific temporal segments in videos based on natural language queries, enabling more intuitive video search and navigation across multiple domains.

## Features

- **Multi-Domain Support**: Covers diverse video domains for robust retrieval
- **Natural Language Queries**: Find video moments using free-form text descriptions
- **Temporal Localization**: Precise start and end time prediction for relevant segments
- **Benchmark Dataset**: Comprehensive evaluation metrics and baseline results

## Dataset

The dataset encompasses videos from multiple domains with fine-grained temporal annotations:

- **Video Sources**: [YouTube/Streaming Services/ open video repositories]
- **Annotations**: Natural language queries with corresponding temporal boundaries
- **Statistics**: [Number of videos: 200, queries: 809, domains: 4 (Surveillance/ Accident/ Football/ Cooking), and average video/query lengths: 7.56s]

### Dataset Structure

```
dataset/
├── Surveillance/                # 50 videos related to surveillance scenarios
│   ├── videos/                  # Trimmed video clips
│   ├── individual_annotations/  # Annotation files for each video/query
│   ├── all.csv                  # Contains video_name, action, start_frame, end_frame
│   └── actions.txt              # List of all action labels
│
├── Accident/                    # 50 accident-related videos
│   ├── videos/
│   ├── individual_annotations/
│   ├── all.csv
│   └── actions.txt
│
├── Football/                    # 50 football match videos
│   ├── videos/
│   ├── individual_annotations/
│   ├── all.csv
│   └── actions.txt
│
└── Cooking/                     # 50 cooking activity videos
    ├── videos/
    ├── individual_annotations/
    ├── all.csv
    └── actions.txt
```

## Results

### Performance Metrics

| Domain | R@1, IoU=0.5 | R@1, IoU=0.7 | mIoU |
|--------|--------------|--------------|------|
| Domain 1 | XX.XX% | XX.XX% | XX.XX |
| Domain 2 | XX.XX% | XX.XX% | XX.XX |
| Domain 3 | XX.XX% | XX.XX% | XX.XX |
| **Average** | **XX.XX%** | **XX.XX%** | **XX.XX** |

### Qualitative Examples

[Add visualizations or examples of successful retrievals]

## Citation

If you use this dataset or code in your research, please cite:

```bibtex
@article{yourname2024multidomain,
  title={A Multi-Domain Video Moment Retrieval Dataset},
  author={Your Name and Collaborators},
  journal={Conference/Journal Name},
  year={2024}
}
```

## Dataset Access

The dataset is publicly available on Mendeley Data. You can access and download it from the following link:

**[https://data.mendeley.com/datasets/sn4g76n5xx/1](https://data.mendeley.com/datasets/sn4g76n5xx/1)**

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Guidelines

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [List any acknowledgments, funding sources, or related work]
- Thanks to all contributors who helped with dataset annotation
- Built upon [relevant frameworks/libraries]

## Contact

- **Author**: Ahammed Moin Khan
- **Email**: ahmedyamin776@gmail.com
- **Project Link**: [https://github.com/khan4677/A-Multi-Domain-Video-Moment-Retrieval-Dataset]

## Updates

- **[2024-03]**: Initial release

---

For more information, please open an issue.
