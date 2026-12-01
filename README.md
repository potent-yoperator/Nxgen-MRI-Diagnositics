[README.md](https://github.com/user-attachments/files/35653020/README.md)
# Analyzing Brain Tumor MRI Scans with DINO and SA-TransUNet Pipeline



##### **Background**

&#x20;

According to Jefferey Hinton, hundreds of thousands of patients are misdiagnosed each year. While these numbers might seems staggering, some neural network models have already proven to be less error prone at humans in some diagnostic contexts when working with multiple agents, so developing technologies that further this end will eventually solve the need for more medical physicians. As an educational exercise, We aim to develop a pipeline that decides whether a patient has a brain tumor from T1 MRI scans, the type of brain tumor, and its corresponding segmentation masks. 

##### 

##### **Overview**



This project uses a vision transformer from the DINO family to extract features from the BRISC MRI dataset's images to classify them according to 4 classes (: (G) glioma, (M) meningioma, (P) pituitary tumor, or (N) no tumor) as done in \[1]. Using an SVM head leads to better results than the MLP. For tumor positive examples, we borrowed an SA-TransUNet model \[2] to create segmentation masks. A final hardcoded python script generates a report for each output showing the original MRI scans, the predicted tumor type, its corresponding mask, and suggested websites containing information about the tumor type, possible treatments, relevant information, and next steps.



##### **NEW Diagram Workflow**



Data preprocessing  -> NEURAL COMP1  -> NEURAL COMP2 -> Generate Diagnostic Report

&#x09;	       4-classifier     Segmentation 





##### **Google Drive** 



**NOTE:** when programming the .ipynb files I hardcoded the paths, so they might need to be changed since I moved them to a single folder to share.



https://drive.google.com/drive/folders/10KGwKTI1Dsz\_qcMMu-1BI5BsthOh6k35?usp=sharing



##### **References** 



\[1] https://doi.org/10.3390/electronics15050952

\[2] https://github.com/mohassan5286/Brain-Tumor-Segmentation-BRISC-2025

