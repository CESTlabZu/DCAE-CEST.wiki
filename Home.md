Welcome to the DCAE-CEST wiki!

The DCAE-CEST model is a modified and refined version of the Denoising Convolutional Autoencoder (DCAE) that is specifically designed for CEST Z-spectrum denoising. Unlike the original DCAE, the DCAE-CEST model is trained using one-dimensional data and employs a curriculum learning process [1], which is a systematic training approach under constrained circumstances. This process helps to optimize the model's performance by gradually increasing the complexity of the training data as the model becomes more proficient in handling simpler data.

The DCAE-CEST model offers the flexibility of fine-tuning to reduce or eliminate the bias effect that may exist in the direct denoised versions [2]. This is achieved by adjusting the model's parameters to better fit the specific characteristics of the CEST Z-spectrum data being analyzed. The result is a more accurate and reliable denoising process that can improve the quality of CEST Z-spectrum images and enhance the detection of biomarkers and other important features.

The MATLAB implementation sample code can be found at:- https://github.com/CESTlabZu/DCAE-CEST



1. Wang X, Chen Y, Zhu W. A Survey on Curriculum Learning. IEEE Transactions on Pattern Analysis and Machine Intelligence 2022;44(9):4555-4576.
2. Dziadosz M, Rizzo RA-O, Kyathanahally SA-O, Kreis RA-O. Denoising single MR spectra by deep learning: Miracle or mirage? (1522-2594 (Electronic)).