# Spotting eye disease in a photograph

Three common diseases, cataract, glaucoma and the eye damage caused by diabetes, can be seen in a photograph of the back of the eye. Caught early, they're treatable. Caught late, they take your sight.

This notebook trains a program to sort such photographs into those three plus healthy.

## How it works

Training a network from nothing needs millions of pictures. Instead I borrow one.

**VGG16** is a well-known network already trained on millions of everyday photographs. In the process it learned the general vocabulary of images: edges, textures, circles, patterns. That vocabulary is as useful for an eye as for a car.

So the trained layers are kept and frozen, and only a small new part on top is trained to name the four groups. This is called **transfer learning**. It's why this runs in minutes on a free machine instead of days on a cluster.

The pictures are resized to 224 by 224 pixels, which is what the network expects, and 955 of them are set aside for testing.

## How well does it work?

The notebook shows 82.4% right on those 955. **Don't read much into that.** The table it reads lists most photographs twice, and the split is random, so about 79% of the test photographs had an identical copy in the training set. This is called **data leakage**. A fair test would remove the copies and keep each patient on one side only. I haven't done that yet, so the real figure is unknown.

## Try it yourself

```bash
git clone https://github.com/ralegionc/Eye-Disease-Detection-using-VGG16
```

Open `Eye Disease detection.ipynb` in Google Colab, which gives you a free graphics card, and run the cells from the top. You need a dataset of retina photographs; the one used here is on Kaggle and is free with an account.

If you want to understand one thing from this notebook, make it the moment the borrowed layers are frozen. Everything else follows from that.

## What it can't tell you

- **This is not a diagnosis.** It's a student project, and it must never be used on a real patient.
- **A real eye can have several things wrong at once.** Four tidy groups is not how medicine works.
- **Photographs come from particular cameras and clinics.** A program trained on one set often does much worse on another.
- **The labels have mistakes.** The rule for diabetic damage says yes to every eye of a diabetic patient, even when the doctor's note for that eye mentions none.

## A related project

[Ocular-Disease-Recognition](https://github.com/ralegionc/Ocular-Disease-Recognition) uses the same photographs and breaks the result down by disease. It has the same leakage problem.

## Finding your way around the code

One notebook, read it from the top: load the pictures, build the network with its head replaced, train, then test.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) is the original description of the method.
