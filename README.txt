BRAIN TUMOUR MRI CLASSIFICATION - FINAL PACKAGE (v2)
=====================================================

Research demonstrator only - not a medical device.

Everything here comes from one full run of brain-tumor-classification-v2.ipynb on Kaggle
(GPU T4 x2, all 4 models x 3 seeds retrained; ViT / ViT_GRU use the ImageNet-pretrained ViT-Base).


WHAT CHANGED IN v2
------------------
- Tables 5.16 and 5.17 use a PATIENT-level bootstrap (supervisor's condition): in each of 1,000
  resamples (seed 42) the patients are drawn with replacement and all slices of every drawn patient
  are taken (a patient drawn twice counts twice). Kaggle images have no patient IDs, so they are
  resampled per image. Figshare patients come from the PID field of each .mat file.
- Per-image predictions, label/index files and per-slice Grad-CAM results are saved, so every table
  can be recomputed without retraining.
- Data, preprocessing, splits, models, seeds and hyper-parameters are unchanged.


TABLE 5.16 - dAUC (Kaggle - Buda), seed 42
  Buda test: 17 patients / 533 slices; Kaggle: 7013 images; skipped resamples: 0
  model           dAUC     patient-level 95% CI   old slice-level 95% CI
  ResNet50        -0.197   [-0.226, -0.162]   [-0.221, -0.170]
  EfficientNetB0  -0.182   [-0.209, -0.149]   [-0.206, -0.156]
  ViT             -0.467   [-0.497, -0.430]   [-0.490, -0.440]
  ViT_GRU         -0.404   [-0.427, -0.381]   [-0.424, -0.382]

TABLE 5.17 - dIoU (Figshare - Buda), best seed (42 for all models)
  Buda: 17 patients / 192 slices; Figshare: 233 patients / 3031 slices; skipped resamples: 0
  model           dIoU     patient-level 95% CI   old slice-level 95% CI
  ResNet50        -0.155   [-0.193, -0.117]   [-0.178, -0.131]
  EfficientNetB0  -0.221   [-0.275, -0.168]   [-0.250, -0.189]
  ViT             -0.055   [-0.078, -0.033]   [-0.068, -0.043]
  ViT_GRU         -0.082   [-0.120, -0.047]   [-0.104, -0.064]


CONTENTS
--------
brain-tumor-classification-v2.ipynb   the notebook, run end to end, with all outputs
brain-tumor-classification-v2.html    the same notebook as a web page (opens in any browser)
brain_tumour_EfficientNetB0_float16.tflite, model_metadata.json, labels.txt
                                      phone-app model files (decision threshold 0.396)
model_prediction_guide.txt            how to use the model in the Flutter app (numbers updated)
results/                              all result tables (.csv), including
                                        rq1_auc_drop_bootstrap_patient.csv  (Table 5.16)
                                        rq3_iou_drop_bootstrap_patient.csv  (Table 5.17)
                                        rq3_gradcam_per_slice.csv, predictions_per_image.csv.gz,
                                        buda / kaggle / figshare index files
results/runs/                         cached predictions and training history of every model and seed
figures/                              all figures
tflite_variants/                      float32, dynamic-range and int8 models (quantisation section)
previous_version/                     the earlier notebook (slice-level bootstrap), kept for reference

The trained Keras weights (about 7 GB) are not included; they stay in the Kaggle notebook's output.


KAGGLE
------
Inputs: datasets mateuszbuda/lgg-mri-segmentation, masoudnickparvar/brain-tumor-mri-dataset,
ashkhagan/figshare-brain-tumor-dataset; model keras/vit (vit_base_patch16_224_imagenet, version 3).
Settings: GPU, internet on. Run with Save Version -> Save & Run All.
