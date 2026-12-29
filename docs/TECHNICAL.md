# Eye-Disease-Detection-using-VGG16: technical write-up

For a plain-language introduction, start with the [README](../README.md).
For illness identification in medical pictures, image processing is important. These illness
detection and classification techniques are unique to each human organ and picture type. It is possible to
automate and/or aid doctors in clinical diagnosis by using image processing and machine learning
methods. This article explains how to identify eye disorders using different image processing and machine
learning methods. The suggested deep neural network model aids in the early detection of illnesses
including Cataract, Diabetic Retinopathy, and Glaucoma. It may prompt people to seek the advice of an
ophthalmologist for a screening. 

**Known problem:** the notebook loads 9,544 images from only 4,923 different files and splits them at random, so on average 79% of test images are also in the training set. The 82.4% test accuracy is inflated by an unknown amount. No comparison with other models was run.
