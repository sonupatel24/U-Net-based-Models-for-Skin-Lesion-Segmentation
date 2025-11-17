# U-Net Skin Lesion Segmentation - Quick Summary

**Project**: Deep learning model for automated skin lesion boundary detection in dermoscopic images.

**Model**: U-Net architecture with 31M parameters, encoder-decoder structure with skip connections.

**Architecture**: 4 encoder blocks (64→512 filters) → bridge (1024 filters) → 4 decoder blocks with upsampling.

**Training**: 
- 200 images (160 train, 40 validation)
- Binary crossentropy loss, Adam optimizer
- Data augmentation: rotation, shift, flip
- Early stopping with model checkpointing

**Output**: Binary segmentation masks (256×256) identifying lesion regions.

**Performance**: Expected 85-95% accuracy, 0.70-0.85 Mean IoU on validation data.

**Framework**: TensorFlow/Keras 2.10+
