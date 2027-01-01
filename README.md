<img width="2688" height="1512" alt="Gemini_Generated_Image_4927e7cf661323db" src="https://github.com/user-attachments/assets/0d4df9f7-2b75-4cb3-a0f1-87a395d60496" />
# CNN-Fashion-MNIST
Architecture Highlights:

5 Conv2d layers (scaling channels from 1 → 64 → 192 → 384 → 256 → 256) with ReLU and MaxPool2d

AdaptiveAvgPool2d((6, 6)) to keep feature dimensions consistent

Fully connected classifier (9,216 → 4,096 → num_classes) with Dropout to reduce overfitting

Training Results (100 Epochs):

Test Accuracy: 91.17% (evaluated across 12,000 images)

Final Training Loss: 0.0884

Top Performers: Trouser (99% F1), Bag (98% F1), Sandal (98% F1), and Ankle Boot (97% F1)
