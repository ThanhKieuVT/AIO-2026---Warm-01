# Dog and Cat images classified using Convolutional Neural Networks 
## 1. Introduction

In recent years, Computer Vision (CV) has become one of the most rapidly developing fields of Artificial Intelligence. CV enables computers to see and understand the content of images and videos, thereby unlocking many important real-world applications such as face recognition, autonomous vehicles, security surveillance, healthcare, and e-commerce.

One of the fundamental and important problems in Computer Vision is **Image Classification** — the task of assigning a label to each input image. In this problem, the system must learn how to extract meaningful features from images in order to make accurate predictions about the class to which an image belongs.

In this project, we focus on the **Dog vs. Cat Classification** problem — a classic task often used as an introductory example for deep learning models in image processing. Although the problem structure is relatively simple, real-world image data still contains many complex variations, requiring the model to learn spatial features at multiple levels.

To address this problem, we employ **Convolutional Neural Networks (CNNs)** — a neural network architecture specifically designed for image data. CNNs are capable of automatically learning spatial features such as edges, corners, textures, and object structures, enabling high performance in computer vision tasks.

The goal of this project is to build a CNN model that can accurately classify input images into two classes: `dog` or `cat`, while also helping learners better understand the end-to-end process of building a complete image classification system.

## 2. Motivation

Although humans can easily distinguish between dogs and cats within seconds, this task is far from trivial for computers. Real-world images can vary significantly in terms of:

- Camera angles  
- Lighting conditions  
- Image size and resolution  
- Object poses  
- Background context  

These factors make rule-based image classification approaches impractical. As a result, machine learning models — especially deep learning — have become the optimal choice for image processing tasks.

The dog vs. cat classification problem is commonly used as a **benchmark** in the field of CV for several reasons:

- The problem structure is simple and intuitive  
- The dataset is rich and easily accessible  
- It is challenging enough to demonstrate the power of CNNs  
- It is well-suited for beginners in Deep Learning  

**Convolutional Neural Networks (CNNs)** have demonstrated superior performance in image classification tasks due to their ability to:

- Automatically learn features from raw data  
- Reduce the number of parameters compared to fully connected networks  
- Preserve spatial information within images  

Through this project, we aim to:

- Gain a deeper understanding of how CNNs work in image classification tasks  
- Practice the complete deep learning workflow, from data preparation to training and evaluation  
- Build a foundation for tackling more complex Computer Vision problems in the future  

## 3. Problem Formulation

### 3.1. Input

The input to the model is an RGB color image represented as a tensor:

$$
x \in \mathbb{R}^{H \times W \times 3}
$$

where:

- $H$ denotes the image height  
- $W$ denotes the image width  
- 3 corresponds to the three RGB color channels  

Before being fed into the model, images are preprocessed (e.g., resizing, normalization, etc.) to ensure consistent size and appropriate formatting.

### 3.2. Output

The output of the model is a label:

$$
y \in \{0, 1\}
$$

where:

- 0 = cat  
- 1 = dog

### 3.3. Learning Model

The objective of the task is to learn a mapping function:

$$
f: x \rightarrow y
$$

such that for an input image not seen during training, the model can still correctly predict the corresponding label.

To achieve this, we use a **Convolutional Neural Network (CNN)** consisting of convolutional layers, pooling layers, and fully connected layers to extract and aggregate important features from images.

### 3.4. Loss Function

The model employs the **Categorical Crossentropy** loss function in combination with an output layer containing two nodes with a Softmax activation. This approach allows the model to estimate separate probabilities for each class and provides a foundation for extending the task to multi-class classification problems in the future.

## 4. Dataset & Exploratory Data Analysis (EDA)

When working on an image classification project, if you don’t understand the data, it’s very difficult to train an effective model. EDA is the step that helps you review the dataset before feeding it to the model.

For this project, our dataset was taken from Kaggle and contains **25,000 images** of dogs and cats. A convenient point of this dataset is that the label is embedded directly in the file name. For example, files typically look like `cat.1234.jpg` or `dog.5678.jpg`. This makes labeling fast, but you must be careful not to let your pipeline accidentally use the file name as a “feature” for classification.

The goal is to train the model on the training set and predict labels for the test set, which contains **12,500 images** whose file names are just numbers (no labels in the name). The task is to predict the **probability of being a dog** for each image, with the convention **1 = dog**, **0 = cat**.

### 4.1. Checking label distribution

Before training, we check whether the dataset is class-imbalanced. This dataset is fairly balanced (close to 50/50), so it doesn’t require complicated rebalancing techniques. Our team further split the dataset into 3 smaller subsets:

- **Training set**: 20,000 images, used for the model to learn
- **Validation set**: 2,500 images, used to evaluate quality on unseen data during training
- **Testing set**: 2,500 images, this is an internal test used for a final check before running the model on Kaggle’s 12,500-image test set

![dataset](./image/dataset.png)

### 4.2. Inspecting images

For image inspection, we first need to check the size, format, and diversity of the data. Our dataset includes images from many different sources on the internet and is quite diverse: some are taken with phones, some are more professional, some are close-ups, some are zoomed out, some have indoor backgrounds, and some have outdoor backgrounds. In addition, a few difficult images may include humans, or more than one cat or dog.

Images in this dataset are typically **.jpg**, in color (RGB), and have **non-uniform** sizes. Since a CNN requires inputs of the same size, you must **resize** them to a fixed shape. In this project, we resized images to **128×128** to balance speed and accuracy.

![sample_dog](./image/sample_dog.png)

![sample_cat](./image/sample_cat.png)

Most images fall into a few common size clusters, but there are some outliers: very small images, extremely large images, very wide images, or very tall images. If you don’t crop/pad properly, images can become distorted, which can make the model’s job harder. We also need to check for corrupted files, files that load but have incorrect color channels, or images that are so small that resizing causes heavy pixelation. Overall, this dataset is large enough for the model to learn real visual features.

## 5. Metric & Evaluation Strategy

After understanding the dataset, we need to decide how to measure model quality. It may sound simple—just classify cat vs dog—so the natural metric is **accuracy**. However, if you only look at a single accuracy number, it’s very easy to misjudge the model’s true quality, because in practice it might only learn a few easy patterns or be overfitting.

### 5.1. Accuracy

As mentioned, accuracy alone is not sufficient to fully evaluate a model, but it is still a core and important metric. It answers this question:

> “Out of all images, how many did the model predict correctly?”

The formula is straightforward: accuracy equals the **number of correct predictions** divided by the **total number of predictions**:

$$
Accuracy = \frac{\text{Number of correct predictions}}{\text{Total number of predictions}}
$$

Another reason accuracy makes sense here is that the number of cats and dogs is relatively balanced in this dataset. If the data were heavily imbalanced (for example 95% dogs, 5% cats), accuracy could be misleading and make it hard to tell whether the model is actually good. Therefore, accuracy is a reasonable metric to use as an “overall score” when reporting results.

However, accuracy has a limitation: it tells you how often the model is right, but not **how** it is wrong or **where** it is wrong. That’s why our EDA and report also include an important tool: the **Confusion Matrix**.

### 5.2. Confusion Matrix

A confusion matrix helps you see where and how the model makes mistakes. Specifically:
- How many **cat** images are incorrectly predicted as **dog**
- How many **dog** images are incorrectly predicted as **cat**

In binary classification, the confusion matrix has 4 cells:
- **True Positive (TP)**: dog → predicted dog
- **True Negative (TN)**: cat → predicted cat
- **False Positive (FP)**: cat → predicted dog
- **False Negative (FN)**: dog → predicted cat

Suppose you have 100 validation images:
- 50 cats, 50 dogs  
  The model predicts 92 correctly → accuracy = 92%

But the confusion matrix may show:
- The model misclassifies 6 cat images as dogs (FP=6)
- The model misclassifies 2 dog images as cats (FN=2)

![example_matrix](./image/example_matrix.png)

From this, we can immediately see the model may be biased toward predicting dogs more correctly (or it struggles with cat images whose backgrounds look similar to dog images). This is information that accuracy alone cannot reveal. Another reason the confusion matrix is important is that when you improve the model, you don’t only want “higher accuracy”—you also want to reduce the specific type of errors you care about.

---

### 5.3. Classification report

In this problem, mistaking a cat for a dog or a dog for a cat is usually equally bad, so accuracy is enough to get started. But to be more complete, we also consider **Precision** and **Recall**, which help us interpret the confusion matrix more deeply. In simple terms:

- **Precision (assume for class dog)**:  
  Among all images the model predicts as “dog”, how many are truly dogs?  
  High precision means the model rarely “assigns dog” incorrectly.

- **Recall (assume for class dog)**:  
  Among all true dog images, how many did the model find?  
  High recall means the model rarely “misses dogs”.

- **F1-score**: the harmonic mean of precision and recall

$$
F1 = \frac{2*Precision*Recall}{Precision + Recall}
$$

    F1 is only high when both precision and recall are high, used when you want the model to **not make many mistakes** and also **not miss many things**.

With a balanced Cats vs Dogs dataset, Precision/Recall are often used to compare different model versions when **accuracy is similar**, and to understand which direction the model’s errors lean.

### 5.4. Validation

A common mistake, as mentioned, is to train a model and then conclude it is good just because training accuracy is high. But as discussed, accuracy alone is not enough to judge whether the model is truly good. The model may completely “memorize” the training images and fail to generalize—this is called **overfitting**.

A simple way to understand **overfit (overfitting)** is: the model learns the training data too thoroughly, to the point that it remembers specific details of the training set, including noise. In that case, training accuracy can be very high (or training loss very low), but when you evaluate on other datasets different from the training data, accuracy drops—sometimes a lot. That’s why we split the dataset into two additional subsets: a validation set and an internal testing set.

Common split ratios are 80/10/10 (or 80/20 if you only need two sets) or 70/15/15 (70/30). The most important point is to keep the cat/dog distribution balanced across train/validation/test, and to ensure that validation/testing data are truly independent from training data.

> Validation is like a midterm exam. The model learns from the training data, but the score must be based on validation data to see whether it truly understands or just memorized.

## 6. CNN Architecture and Solution for Image Classification

In this section, we delve into the methodology employed to solve the **Cats vs. Dogs Classification** problem. Instead of relying on traditional Machine Learning algorithms (such as SVM or KNN), which struggle with unstructured data like images, this project utilizes **Convolutional Neural Networks (CNN)** – the backbone of modern computer vision.

### 6.1. Problem Formulation

The problem is defined as a **Binary Classification** task.
Given a dataset $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^{N}$, where:

* $x_i \in \mathbb{R}^{H \times W \times C}$: The input image (in this project, images are resized to $128 \times 128 \times 3$).
* $y_i \in \{0, 1\}$: The corresponding label (0: Cat, 1: Dog).
<figure style="text-align: center;">
  <img src="./image/dogcat.png" 
       alt="dogcat" 
       width="999">
  <figcaption>
    <em>Cats vs. Dogs Classification </em>
  </figcaption>
</figure>
The objective is to train a mapping function $f(x; \theta)$ (a CNN model with parameters $\theta$) such that the prediction $\hat{y} = f(x)$ minimizes the **Loss Function** over the dataset.

### 6.2. Why Choose CNN?

Traditional Fully Connected Networks (MLP) face two major limitations when processing images:

1.  **Parameter Explosion:** A color image of size $128 \times 128$ contains $128 \times 128 \times 3 = 49,152$ pixels. If a standard MLP is used, the number of weights becomes unmanageably large, leading to severe *Overfitting*.
2.  **Loss of Spatial Information:** Flattening the image into a 1D vector destroys the spatial relationships between neighboring pixels (e.g., the right eye is always near the nose).



**CNNs solve these issues through three key mechanisms:**

* **Local Connectivity:** Neurons are connected only to a small region of the input image (Receptive Field).
* **Parameter Sharing:** The same filter (kernel) is swept across the entire image, significantly reducing the number of parameters.
* **Translation Invariance:** The ability to recognize an object regardless of its position within the image [1].

### 6.3. Detailed Model Architecture

The model follows a **Sequential** architecture, consisting of two main components: the **Feature Extractor** and the **Classifier**.

#### 6.3.1. Feature Extractor (Convolutional Blocks)

This component is responsible for transforming the raw input (pixels) into abstract features (edges, textures, shapes).

##### a. Convolutional Layer
This is the core building block. A filter (kernel) $K$ of size $k \times k$ slides over the input image $I$. The value at position $(i, j)$ of the output Feature Map is calculated via the convolution operation:

$$
(I * K)_{ij} = \sum_{m=0}^{k-1} \sum_{n=0}^{k-1} I(i+m, j+n) \cdot K(m, n) + b
$$



* **Project Implementation:** We use $3 \times 3$ kernels with an increasing number of filters (e.g., 32 $\rightarrow$ 64 $\rightarrow$ 128) to learn features ranging from simple to complex.

##### b. Activation Function
After each convolutional layer, a non-linear activation function, **ReLU (Rectified Linear Unit)**, is applied to help the model learn complex patterns:

$$
f(x) = \max(0, x)
$$

ReLU addresses the *Vanishing Gradient* problem more effectively than Sigmoid or Tanh in deep networks [2].

##### c. Pooling Layer
We use **MaxPooling** ($2 \times 2$) to reduce the spatial dimensions of the Feature Map by half.


* **Purpose:** Reduces computational cost and makes the model invariant to small translations/shifts of the object.

#### 6.3.2. Classifier (Fully Connected Block)

Once features are extracted, the data is passed to a Fully Connected network for decision-making.

1.  **Flatten:** Unrolls the 3D tensor (e.g., $16 \times 16 \times 128$) into a 1D vector.
2.  **Dense Layers:** Fully connected hidden layers.
3.  **Dropout:** A regularization technique that randomly "drops" a percentage of neurons (e.g., 50%) during training to prevent Overfitting [3].

#### 6.3.3. Output Layer

Based on the inference logic, the model supports binary output using the **Sigmoid** activation function:

$$
\sigma(z) = \frac{1}{1 + e^{-z}}
$$

* The output value $\hat{y} \in [0, 1]$ represents the probability that the image is a "Dog".
* If $\hat{y} < 0.5 \rightarrow$ Cat, $\hat{y} \ge 0.5 \rightarrow$ Dog.

> **Note:** In the deployment code, we implement a **confidence threshold** (`CONFIDENCE_THRESHOLD = 0.7`). If the predicted probability falls within the ambiguous range of $(0.3, 0.7)$, the system returns **"Unknown"**. This safety mechanism prevents the model from making uncertain guesses on noisy data.

### 6.4. Loss Function & Optimizer

* **Loss Function:** We use **Binary Cross-Entropy**:
    $$
    L = -\frac{1}{N} \sum_{i=1}^{N} [y_i \log(\hat{y}_i) + (1 - y_i) \log(1 - \hat{y}_i)]
    $$
    This function heavily penalizes predictions that are confident but wrong.

* **Optimizer:** We employ **Adam** (Adaptive Moment Estimation). It is currently one of the most popular optimization algorithms due to its ability to adapt learning rates for individual parameters, leading to faster convergence compared to traditional SGD [4].

### 6.5. Architecture Summary

Below is a summary of the proposed model architecture (compatible with the input size of 128 used in the code):

| Layer (Type) | Output Shape | Param # | Function |
| :--- | :--- | :--- | :--- |
| **Input** | (128, 128, 3) | 0 | RGB Image Input |
| **Conv2D + ReLU** | (126, 126, 32) | ~896 | Low-level feature extraction |
| **MaxPooling2D** | (63, 63, 32) | 0 | Dimensionality reduction |
| **Conv2D + ReLU** | (61, 61, 64) | ~18K | Mid-level feature extraction |
| **MaxPooling2D** | (30, 30, 64) | 0 | Dimensionality reduction |
| **Conv2D + ReLU** | (28, 28, 128) | ~73K | High-level feature extraction |
| **MaxPooling2D** | (14, 14, 128) | 0 | Dimensionality reduction |
| **Flatten** | (25088) | 0 | Vectorization |
| **Dense + ReLU** | (512) | ~12.8M | Non-linear relationship learning |
| **Dropout (0.5)** | (512) | 0 | Regularization (Anti-Overfitting) |
| **Dense (Output)** | (1) | 513 | Probability Prediction (Sigmoid) |

## 7. Training and Evaluating a CNN

**Source Code:** [Kaggle Notebook](https://www.kaggle.com/code/thanhkieuvo/conq011-cats-vs-dogs-classification-using-cnn/edit) 

### 7.1. Motivation and Training Philosophy

In image classification tasks—such as distinguishing between Cats and Dogs, we are easily misled by a single metric: **training accuracy**. A model can easily achieve 99% training accuracy by simply "memorizing" the dataset, yet fail spectacularly on new images.

<figure style="text-align: center;">
  <img src="./image/generalization_vs_overfitting.png" 
       alt="Generalization vs. Overfitting" 
       width="700">
  <figcaption>
    <em>Comparison between Generalization (left) and Overfitting (right). A good model (Generalization) finds a smooth boundary separating the majority of data, while an Overfitting model tries to "memorize" every outlier, creating a complex and ineffective boundary.</em>
  </figcaption>  
</figure>

Therefore, the guiding principle of our training approach is simple but critical:

> **"A well-trained model is one that converges stably and generalizes reliably to unseen data."**

This philosophy dictates every choice we make, from evaluation strategies to optimization techniques.

### 7.2. Evaluation Strategy

To ensure our model learns meaningful patterns rather than noise, we implemented two key dynamic strategies during training.

#### 7.2.1. EarlyStopping: Preventing Overfitting by Design

We don't purely rely on a fixed number of epochs. Instead, we use **EarlyStopping** to monitor the validation loss.
*   **Mechanism:** If the validation loss does not improve for **10 consecutive epochs** (patience = 10), training terminates.
*   **Restoration:** The weights from the best performing epoch are automatically restored.

**Why this matters:**
1.  **Generalization:** It stops the network before it starts "memorizing" the training data.
2.  **Efficiency:** It saves computational resources by avoiding unnecessary training cycles.

#### 7.2.2. ReduceLROnPlateau: Adaptive Refinement

Learning a model is like descending a mountain. At first, you take big steps (large learning rate), but as you get closer to the destination (the minimum), you need to take smaller, more careful steps.

<figure style="text-align: center;">
  <img src="./image/loss_landscape_adaptive_lr.png" 
       alt="Loss Landscape Strategy" 
       width="700">
  <figcaption>
    <em>"Mountain Descent" Strategy with Adaptive Learning Rate. Initially, we take large steps (High Learning Rate) to descend quickly, but as we near the goal, we need smaller steps to precisely refine the path into the global minimum.</em>
  </figcaption>  
</figure>

We applied **ReduceLROnPlateau** to automatically lower the learning rate when validation performance stagnates. This allows the optimizer to:
*   Escape shallow local minima.
*   Refine parameter space with high precision.

*Empirically, this was the key factor in squeezing out that final 1-2% of accuracy.*

 

### 7.3. Training Configuration

Reproducibility is the bedrock of scientific computing. Here is the standard yet robust configuration used to achieve our results:

| Component | Choice | Reason |
| :--- | :--- | :--- |
| **Optimizer** | RMSprop (or Adam) | Robust handling of sparse gradients. |
| **Initial Learning Rate** | 0.001 | Standard starting point for convergence speed. |
| **Loss Function** | Binary Crossentropy | The mathematical standard for binary classification. |
| **Metric** | Accuracy | Intuitive measure of performance. |

 

### 7.4. Experimental Results

The proposed strategy resulted in smooth, stable convergence. The quantitative results speak for themselves:

| Dataset Split | Accuracy | Loss |
| :--- | :--- | :--- |
| **Training** | **95.63%** | **0.1099** |
| **Validation** | **94.48%** | **0.1343** |
| **Testing** | **94.40%** | **0.1434** |

<figure style="text-align: center;">
  <img src="./image/loss.png" 
       alt="Learning Curves" 
       width="700">
  <figcaption>
    <em><strong>Learning Curves</strong> (Training vs. Validation Loss/Accuracy over time). The two lines track closely together, indicating no severe overfitting.</em>
  </figcaption>  
</figure>

**Key Takeaway:** The small gap (**~1.15%**) between Training and Validation accuracy is the hallmark of effective **generalization**. The model hasn't just memorized the cats and dogs; it understands what they look like.

 

### 7.5. Analysis: Why the Model Performs Well

We attribute the model's success to three core design components.

#### 7.5.1. Hierarchical Feature Learning
Our 4-layer Convolutional architecture enables **hierarchical feature extraction**:
*   **Early Layers:** Capture edges, textures, and simple geometry.
*   **Deep Layers:** Encode high-level semantics (e.g., ears, snouts, global shapes).

This depth provides enough capacity to learn without being so complex that it becomes unmanageable.

#### 7.5.2. Regularization as Core Design
A model of this capacity would normally overfit. We prevented this using a "three-pillar" defense:
1.  **Dropout:** Randomly deactivates neurons to prevent them from relying too much on each other (co-adaptation).
2.  **Batch Normalization:** Stabilizes the learning process by normalizing inputs between layers.
3.  **Data Augmentation:** artificially expands the dataset (rotations, zooms), forcing the model to be invariant to position.

#### 7.5.3. Adaptive Optimization
The combination of `ReduceLROnPlateau` and our optimizer choice created a dynamic training schedule. The initial phase focused on rapid descent, while the later phase emphasized fine-grained convergence.

 

### 7.6. Error Analysis

To better understand the model's limitations, we performed a detailed analysis of the misclassified cases after training with 30 epochs.

<figure style="text-align: center;">
  <img src="./image/matrix.png" 
       alt="Confusion Matrix" 
       width="700">
  <figcaption>
    <em>Confusion Matrix.</em>
  </figcaption>  
</figure>

Figure 4 displays the model's confusion matrix. Currently, there remain some misclassified cases, primarily due to:
1.  **Feature Similarity:** Certain dog and cat breeds share similar colors, sizes, and shapes, making it difficult for the model to distinguish them.
2.  **Image Quality:** Images that are blurry, noisy, or where the subject is obscured.

Figure 5 below illustrates a specific example:

<figure style="text-align: center;">
  <img src="./image/classife_dog.png" 
       alt="Misclassified Dog Example" 
       width="700">
  <figcaption>
    <em>An example of a Dog misclassified as a Cat due to confusing camera angles or unclear visual features.</em>
  </figcaption>  
</figure>
 
### 7.7. Future Directions

While ~95% accuracy is excellent, there is always room for improvement. The next steps in our research roadmap include:

*   **Transfer Learning:** Initializing with pre-trained weights from giants like **VGG16** or **ResNet50**. This could potentially push accuracy beyond **98%**.
*   **Fine-Tuning:** Gradually unfreezing the top layers of those pre-trained models to adapt them specifically to our data domain.
*   **Advanced Data Augmentation Strategy:** Applying more complex augmentation techniques (such as Mixup, Cutout) to make the model more robust against the difficult cases analyzed in Section 6.

---

### 📚 References
1. LeCun, Y., et al. (1998). "Gradient-based learning applied to document recognition." *Proceedings of the IEEE*.
2. Nair, V., & Hinton, G. E. (2010). "Rectified linear units improve restricted boltzmann machines." *ICML*.
3. Srivastava, N., et al. (2014). "Dropout: A simple way to prevent neural networks from overfitting." *JMLR*.
4. Kingma, D. P., & Ba, J. (2014). "Adam: A Method for Stochastic Optimization." *ICLR*.
