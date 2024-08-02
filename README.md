# YOLOv5_Bubble



## Getting started

To make it easy for you to get started with GitLab, here's a list of recommended next steps.

Already a pro? Just edit this README.md and make it your own. Want to make it easy? [Use the template at the bottom](#editing-this-readme)!

## Add your files

- [ ] [Create](https://docs.gitlab.com/ee/user/project/repository/web_editor.html#create-a-file) or [upload](https://docs.gitlab.com/ee/user/project/repository/web_editor.html#upload-a-file) files
- [ ] [Add files using the command line](https://docs.gitlab.com/ee/gitlab-basics/add-file.html#add-a-file-using-the-command-line) or push an existing Git repository with the following command:

```
cd existing_repo
git remote add origin https://git.rwth-aachen.de/sharma1/yolov5_bubble.git
git branch -M main
git push -uf origin main
```

## Integrate with your tools

- [ ] [Set up project integrations](https://git.rwth-aachen.de/sharma1/yolov5_bubble/-/settings/integrations)

## Collaborate with your team

- [ ] [Invite team members and collaborators](https://docs.gitlab.com/ee/user/project/members/)
- [ ] [Create a new merge request](https://docs.gitlab.com/ee/user/project/merge_requests/creating_merge_requests.html)
- [ ] [Automatically close issues from merge requests](https://docs.gitlab.com/ee/user/project/issues/managing_issues.html#closing-issues-automatically)
- [ ] [Enable merge request approvals](https://docs.gitlab.com/ee/user/project/merge_requests/approvals/)
- [ ] [Set auto-merge](https://docs.gitlab.com/ee/user/project/merge_requests/merge_when_pipeline_succeeds.html)

## Test and Deploy

Use the built-in continuous integration in GitLab.

- [ ] [Get started with GitLab CI/CD](https://docs.gitlab.com/ee/ci/quick_start/index.html)
- [ ] [Analyze your code for known vulnerabilities with Static Application Security Testing (SAST)](https://docs.gitlab.com/ee/user/application_security/sast/)
- [ ] [Deploy to Kubernetes, Amazon EC2, or Amazon ECS using Auto Deploy](https://docs.gitlab.com/ee/topics/autodevops/requirements.html)
- [ ] [Use pull-based deployments for improved Kubernetes management](https://docs.gitlab.com/ee/user/clusters/agent/)
- [ ] [Set up protected environments](https://docs.gitlab.com/ee/ci/environments/protected_environments.html)

***

## Suggestions for a good README

Every project is different, so consider which of these sections apply to yours. The sections used in the template are suggestions for most open source projects. Also keep in mind that while a README can be too long and detailed, too long is better than too short. If you think your README is too long, consider utilizing another form of documentation rather than cutting out information.

## Name
Deep Learning Approach for Bubble Detection and Segmentation with YOLOv5.

## Description
Interaction between multiple phases especially liquid-gas is one of the most common phenomena in industrial systems. Computer Vision enables modern systems to derive an automated and robust image-processing technique to address this issue. However, diverse experimental conditions still make it a challenging task to overcome. In Deep Learning, instance segmentation has created a niche in various computer vision applications as it aims to provide different instance IDs to objects belonging to the same class. In this paper, we propose a novel approach employing the YOLO (You Look Only Once) an end-to-end deep learning architecture for the detection and segmentation of bubbles in fluid flows. YOLOv5, offers significant improvements in both speed and accuracy compared to its predecessors like YOLOv3. Therefore, we train the YOLOv5 network on a dataset consisting of annotated images representing instances of bubbles across varied fluid flow environments. This paper provides both qualitative and quantitative evaluation of three YOLOv5 networks (small, medium, and extra-large) in detecting and segmenting bubbles with high accuracy and efficiency. Based on the metrics all three YOLOv5 models achieved high precision above 0.98 for bounding box detection and 0.97 for segmentation mask, and high recall value greater than 0.97 for box and 0.96 for mask quality was achieved. The achieved results indicate that the models accurately localize bubbles within the image frame, and distinguish bubble pixels from the background. Also, mean average precision (mAP50-95) consistently exceeds 0.84 across all models for the bounding box and 0.73 for the segmentation mask. The ascertained results emphasize the potential of YOLOv5 architecture as a powerful tool for automated bubble analysis in real-world applications. Our research contributes to advancing the field of deep neural networks in fluid systems and provides a fresh approach for future developments in automated bubble analysis. 


## Visuals
The figure presents a qualitative comparison of the detection and segmentation capabilities of three YOLOv5 models (s, m, and x) on a test dataset containing images with small bubbles. The first column displays the raw images. The subsequent columns show the results obtained using YOLOv5s, YOLOv5m, and YOLOv5x, respectively.

![alt text](image.png)

## Installation
It is imperative to get oneself familiar with Ultralytics YOLOv5 Docs [2] for full documentation on training, testing and deployment. The below provided steps for quickstart examples:

1. git clone repository
2. pip install -r requirements.txt  # install
3. cd yolov5/segment 


## Usage
After successful installation of the above GitHub repository at your local system, follow the command file: yolov5_bubble/command/command.txt, for training, validation, testing of the Yolov5 segementation models (s,m,x).

## Dataset preparation
Figure 1, presents the overview working flow of the generating automatic labeling process using the Segment Anything (SA) model [3]. Once the images and corresponding labels were generated using SAM model, Roboflow [4], was used to manually correct the mislabeled bubbles and finally create an appropriate custom dataset for training the PyTorch-based YOLOv5 model for instance segmentation. The entire workflow of ascertainment of the custom dataset is shown in Figure. 2.
![alt text](image-1.png)
![alt text](image-2.png)

## Training Setup
The experiment deploys Python 3.8.10 and torch 1.9.0+cu102 deep learning framework for YOLOv5 model training and testing on a system with an Intel(R) Xeon (R) W-2155 CPU @ 3.30GHz, 64-bit with 128GB installed RAM, NVIDIA Quadro RTX 6000 24Gb GPU graphics card in Windows 11 operating system with VS Code version 1.89 as source-code editor. The figure below provides a visual representation of the workflow for selecting the best-trained YOLOv5 model for the bubble dataset.
![alt text](image-3.png)
The ascertained results showed that the pre-trained models performed slightly better than the models trained from scratch for all three configurations of YOLOv5s, YOLOv5m, and YOLOv5x with the difference of metrics between 1.5-3%. Therefore, it is better to use the pre-trained model configurations, as transfer learning is faster and more efficient although bubbles were not part of the training data in the COCO dataset.

| Model           | Best Epoch | Time (hours) | Layers | Parameters | GFLOPs | 
|-----------------| ------------- |
| YOLOv5s-seg.pt  | Content Cell  |
| YOLOv5m-seg.pt  | Content Cell  |
| YOLOv5x-seg.pt  |

| Column 1 | Column 2 | Column 3 | Column 4 | Column 5 | Column 6 |
|---|---|---|---|---|---|
| Cell 1-1 | Cell 1-2 | Cell 1-3 | Cell 1-4 | Cell 1-5 | Cell 1-6 |
| Cell 2-1 | Cell 2-2 | Cell 2-3 | Cell 2-4 | Cell 2-5 | Cell 2-6 |
| Cell 3-1 | Cell 3-2 | Cell 3-3 | Cell 3-4 | Cell 3-5 | Cell 3-6 |
| Cell 4-1 | Cell 4-2 | Cell 4-3 | Cell 4-4 | Cell 4-5 | Cell 4-6 |


## Support
For enquiry related to the project, please contact: Amit Sharma (sharma@iob.rwth-aachen.de), Doctoral Researcher, RWTH Aachen University, Germany.

## Authors and acknowledgment
I am eternally greatful to Thomas Echterhof, Moritz Eickhoff, and Christian Wuppermann at Department for Industrial Furnace & Heat Engineering, RWTH Aachen University, for their constant support and review of the scientific work for this project.

## License
For open source projects, say how it is licensed.

## References
[1] Haas, Tim and Schubert, Christian and Eickhoff, Moritz and Pfeifer, Herbert. BubCNN: Bubble detection using Faster RCNN and shape regression network.     Chemical Engineering Science, 2020.
[2] G. Jocher, et al., ultralytics/yolov5: v6.0 - YOLOv5n ‘Nano’ models, Roboflow integration, TensorFlow export, OpenCV DNN support, https://doi.org/10.5281/ zenodo.5563715, Oct. 2, https://github.com/ultralytics/yolov5
[3] Kirillov, Alexander & Mintun, Eric & Ravi, Nikhila & Mao, Hanzi & Rolland, Chloe & Gustafson, Laura & Xiao, Tete & Whitehead, Spencer & Berg, Alexander & Lo, Wan-Yen & Dollár, Piotr & Girshick, Ross. (2023). Segment Anything. https://github.com/facebookresearch/segment-anything
[4] Dwyer, B., Nelson, J. (2022), Solawetz, J., et. al. Roboflow (Version 1.0) [Software]. Available from https://roboflow.com. computer vision.
[5]
[6]
