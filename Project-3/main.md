# Phân loại ảnh Chó và Mèo bằng Convolutional Neural Networks

## 1. Giới thiệu

Trong những năm gần đây, Computer Vision (CV) đã trở thành một trong những lĩnh vực phát triển mạnh mẽ nhất của AI. CV cho phép máy tính nhìn và hiểu được nôi dung trong hình ảnh và video, từ đó mở ra nhiều ứng dụng quan trọng trong đời sống thực tế như nhận dạng khuôn mặt, xe tự hành, giám sát an ninh, y tế và thương mại điện tử.

Một trong những bài toán cơ bản và quan trọng của CV là **Image Classification** – bài toán gán một nhãn cho mỗi hình ảnh đầu vào. Trong bài toán này, hệ thống cần học cách trích xuất các đặc trưng có ý nghĩa từ hình ảnh để đưa ra dự đoán chính xác về lớp mà hình ảnh đó thuộc về.

Trong project này, chúng tôi tập trung vào bài toán **phân loại ảnh chó và mèo (Dog vs Cat Classification)** – một bài toán kinh điển thường được sử dụng như một ví dụ nhập môn cho các mô hình học sâu xử lý ảnh. Mặc dù có cấu trúc bài toán đơn giản, dữ liệu hình ảnh trong thực tế vẫn chứa nhiều biến thiên phức tạp, đòi hỏi mô hình phải học được các đặc trưng không gian ở nhiều mức độ khác nhau.

Để giải quyết bài toán, chúng tôi sử dụng **Convolutional Neural Networks (CNN)** – một kiến trúc mạng nơ-ron được thiết kế đặc biệt cho dữ liệu dạng ảnh. CNN có khả năng tự động học các đặc trưng không gian như cạnh, góc, hoa văn và cấu trúc đối tượng, giúp mô hình đạt hiệu quả cao trong các bài toán thị giác máy tính.

Mục tiêu của project là xây dựng một mô hình CNN có khả năng phân loại chính xác hình ảnh đầu vào thành hai lớp: `dog` hoặc `cat`, đồng thời giúp người học hiểu rõ hơn quy trình xây dựng một hệ thống phân loại ảnh hoàn chỉnh.

## 2. Động lực

Mặc dù con người có thể dễ dàng phân biệt chó và mèo chỉ trong vài giây, nhưng đối với máy tính, đây lại là một nhiệm vụ không hề đơn giản. Hình ảnh trong thực tế có thể khác nhau rất nhiều về:

- Góc chụp  
- Điều kiện ánh sáng  
- Kích thước và độ phân giải  
- Tư thế của đối tượng  
- Bối cảnh nền phía sau  

Những yếu tố này khiến cho việc xây dựng các thuật toán phân loại ảnh dựa trên quy tắc (rule-based) trở nên không khả thi. Do đó, các mô hình học máy, đặc biệt là học sâu, đã trở thành lựa chọn tối ưu cho các bài toán xử lý ảnh.

Bài toán phân loại chó và mèo thường được sử dụng như một **benchmark** trong lĩnh vực CV vì những lý do sau:

- Bài toán có cấu trúc đơn giản, dễ hiểu  
- Dữ liệu phong phú và dễ tiếp cận  
- Đủ thách thức để thể hiện sức mạnh của CNN  
- Phù hợp cho người mới bắt đầu tiếp cận Deep Learning  

**Convolutional Neural Networks (CNN)** đã chứng minh hiệu quả vượt trội trong các bài toán phân loại ảnh nhờ khả năng:

- Tự động học đặc trưng từ dữ liệu thô  
- Giảm số lượng tham số so với mạng fully-connected  
- Bảo toàn thông tin không gian của ảnh  

Thông qua project này, chúng tôi mong muốn:

- Hiểu rõ cách CNN hoạt động trong bài toán phân loại ảnh  
- Thực hành quy trình xây dựng một mô hình học sâu từ dữ liệu đến huấn luyện và đánh giá  
- Tạo nền tảng cho các bài toán Computer Vision phức tạp hơn trong tương lai  

## 3. Mô hình bài toán

### 3.1. Input

Đầu vào của mô hình là một ảnh màu RGB, được biểu diễn dưới dạng tensor:

$$
x \in \mathbb{R}^{H \times W \times 3}
$$

trong đó:

- $H$ là chiều cao của ảnh  
- $W$ là chiều rộng của ảnh  
- 3 tương ứng với ba kênh màu RGB  

Trước khi đưa vào mô hình, các ảnh sẽ được tiền xử lý (resizing, normalization, …) để đảm bảo kích thước và định dạng phù hợp.

### 3.2. Output

Đầu ra của mô hình là một nhãn:

$$
y \in \{0, 1\}
$$

trong đó:

- 0 = cat  
- 1 = dog  

### 3.3. Mô hình học

Mục tiêu của bài toán là học một hàm ánh xạ:

$$
f: x \rightarrow y
$$

sao cho với một ảnh đầu vào chưa từng xuất hiện trong tập huấn luyện, mô hình vẫn có thể dự đoán đúng nhãn tương ứng.

Để thực hiện điều này, chúng tôi sử dụng **Convolutional Neural Network (CNN)** – một mô hình bao gồm các lớp tích chập (convolution), pooling và fully-connected nhằm trích xuất và tổng hợp các đặc trưng quan trọng từ ảnh.

### 3.4. Hàm mất mát

Mô hình sử dụng hàm mất mát **Categorical Crossentropy** kết hợp với lớp đầu ra có 2 node (Softmax). Cách tiếp cận này giúp mô hình đánh giá xác suất riêng biệt cho từng lớp, tạo tiền đề để mở rộng bài toán phân loại đa lớp trong tương lai.

## 4. Dataset & Exploratory Data Analysis (EDA)

Nhóm sử dụng Dataset lấy từ Kaggle, chứa **25,000 ảnh** chó và mèo. Điểm thuận lợi của dataset này chính là nhãn dữ liệu đã nằm ngay trong tên file. Ví dụ file sẽ thường có dạng `cat.1234.jpg` hoặc `dog.5678.jpg`. Điều này giúp tạo label nhanh, nhưng cũng cần cẩn thận không nên để pipeline vô tình dùng tên file như một đặc trưng để phân loại.

Mục tiêu là huấn luyện mô hình trên tập train và dự đoán nhãn cho tập test, với **12,500 ảnh**, tên file là số (không có nhãn trong tên). Nhiệm vụ là dự đoán **xác suất ảnh nào là chó**, với quy ước **1 = dog**, **0 = cat**.

### 4.1. Kiểm tra phân bố của nhãn

Trước khi huấn luyện, cần kiểm tra xem dataset có bị lệch lớp không. Dataset này khá cân bằng (gần 50/50), nên bài toán không đòi hỏi các kỹ thuật cân bằng dữ liệu phức tạp. Nhóm sẽ chia dataset ra thành 3 tập nhỏ:

- **Training set**: 20,000 ảnh, dùng để cho mô hình học
- **Validation set**: 2,500 ảnh, kiểm tra chất lượng trên dữ liệu chưa từng thấy trong quá trình học
- **Testing set**: 2,500 ảnh, đây là bài test nội bộ, dùng để kiểm tra lần cuối trước khi chạy model trên tập test 12,500 ảnh của Kaggle

![dataset](./image/dataset.png)

### 4.2. Kiểm tra ảnh

Trước hết chúng ta cần kiểm tra về kích thước, format, và độ đa dạng của dữ liệu. Dataset được sử dụng có ảnh đến từ nhiều nguồn khác nhau trên internet và có độ đa dạng khá cao: có ảnh chụp bằng điện thoại, có ảnh chụp bằng máy chuyên nghiệp, có ảnh cận cảnh, có ảnh chụp xa, có ảnh nền trong nhà, có ảnh ngoài trời. Một vài ảnh còn có sự xuất hiện con người, hoặc có nhiều hơn một con mèo hoặc con chó.

Về kích thước, có ảnh rất nhỏ, có ảnh cực lớn, có ảnh bề ngang hoặc bề dọc cực lớn. Nếu không crop/pad hợp lý, ảnh có thể bị méo, khiến mô hình gặp khó khăn. 

Ảnh trong bộ này thường là **.jpg**, và là ảnh màu (RGB), có kích thước **không đồng nhất**. Và vì CNN cần input cùng kích thước, nên cần **resize** tất cả các ảnh về một size cố định. Ở project này, nhóm chọn resize ảnh về **128×128** vì nó cân bằng giữa tốc độ và độ chính xác

![sample_dog](./image/sample_dog.png)

![sample_cat](./image/sample_cat.png)

Ngoài ra, cũng cần kiểm tra trong dataset có file hỏng, file đọc được nhưng sai kênh màu, hoặc ảnh quá nhỏ khiến việc resize bị vỡ hạt hay không. Nhìn chung dataset này đủ lớn để model học được những đặc trưng thật của ảnh.

## 5. Metric & Evaluation Strategy

Khi đã hiểu về dataset, chúng ta sẽ cần xác định sẽ đo chất lượng mô hình bằng gì. Hiện có các metric thông dụng sau đây:

### 5.1. Accuracy

Accuracy không đủ để đánh giá model, nhưng nó vẫn là một thông số cốt lõi và quan trọng. Đây cũng là một metric cơ bản và dễ hiểu nhất, nó trả lời đúng câu hỏi:

> “Trong tổng số ảnh, mô hình đoán đúng bao nhiêu ảnh?”

Công thức của nó khá đơn giản, accuracy bằng **số dự đoán đúng** chia cho **tổng số dự đoán**:

$$
Accuracy = \frac{\text{Number of correct predictions}}{\text{Total number of predictions}}
$$

Một điểm hợp lý nữa để sử dụng accuracy, chính là số lượng mèo và chó khá cân bằng trong dataset này. Nếu dữ liệu bị lệch nặng (ví dụ 95% là chó, 5% là mèo) thì accuracy sẽ đánh lừa, khiến chúng ta khó phân biệt được model đang tốt hay xấu. Vậy nên accuracy là một metric hợp lý để dùng làm "điểm tổng quan" khi báo cáo kết quả.

Tuy nhiên, accuracy chỉ cho biết kết quả đúng bao nhiêu, chứ không cho biết mô hình **đang sai kiểu gì** và **đang sai ở đâu**. Vì vậy, trong EDA và báo cáo, nhóm có sử dụng thêm một công cụ quan trọng: **Confusion Matrix**.

### 5.2 Confusion Matrix

Confusion matrix (ma trận nhầm lẫn) giúp bạn nhìn ra mô hình sai ở đâu, sai theo kiểu nào? Cụ thể:
- Có bao nhiêu ảnh **cat** bị đoán nhầm thành **dog**
- Có bao nhiêu ảnh **dog** bị đoán nhầm thành **cat**

Trong bài toán nhị phân, confusion matrix có 4 ô:
- **True Positive (TP)**: dog → đoán dog
- **True Negative (TN)**: cat → đoán cat
- **False Positive (FP)**: cat → đoán dog
- **False Negative (FN)**: dog → đoán cat

Giả sử bạn có 100 ảnh validation:
- 50 mèo, 50 chó  
    Mô hình dự đoán đúng 92 ảnh → accuracy = 92%

Nhưng confusion matrix có thể cho thấy:
- Mô hình đoán nhầm 6 ảnh mèo thành chó (FP=6)
- Mô hình đoán nhầm 2 ảnh chó thành mèo (FN=2)

![example_matrix](./image/example_matrix.png)

Nhìn vào đây, ta có thể hiểu ngay mô hình đang thiên về đoán chó đúng nhiều hơn (hoặc gặp khó với những ảnh mèo có nền giống chó). Đây là thông tin mà accuracy không thể hiện rõ. Ngoài ra, một lý do khiến confusion matrix quan trọng là chúng ta có thể tập trung đúng lỗi đang quan tâm khi cải thiện mô hình.

### 5.3. Classification report

Trong bài toán này, việc nhầm mèo thành chó hay chó thành mèo thường tương đương nhau về mặt bài toán, vì vậy nên accuracy là đủ để bắt đầu. Nhưng để đầy đủ hơn, ta còn có **Precision** và **Recall**, là những metric giúp chúng ta hiểu sâu hơn từ confusion matrix. Hiểu đơn giản như sau:

- **Precision (giả sử tính cho class dog)**:  
    Trong tất cả ảnh mà mô hình đoán là “dog”, có bao nhiêu ảnh thật sự là dog?  
    Precision cao nghĩa là mô hình ít “gán nhầm dog”.

- **Recall (giả sử tính cho class dog)**:  
    Trong tất cả ảnh dog thật, mô hình tìm ra được bao nhiêu ảnh?  
    Recall cao nghĩa là mô hình ít “bỏ sót dog”.

- **F1-score**: trung bình điều hòa giữa precision và recall

$$
F1 = \frac{2*Precision*Recall}{Precision + Recall}
$$

    F1 chỉ cao khi precision và recall cùng cao, dùng khi bạn muốn model **không nhầm nhiều** và cũng **không bỏ sót nhiều**.

Với bài toán cân bằng lớp như Cats vs Dogs, Precision/Recall thường được dùng để so sánh các phiên bản mô hình khi **accuracy tương đương**, và hiểu rõ mô hình đang sai theo hướng nào.

### 5.4. Validation

Một sai lầm phổ biến như đã đề cập là sau khi train xong, chúng ta thấy chỉ số accuracy trên train cao rồi kết luận mô hình tốt. Nhưng như đã nói, accuracy không đủ để đánh giá mô hình tốt hay chưa. Mô hình hoàn toàn có thể “học thuộc” ảnh train và không tổng quát được, hiện tượng này gọi là **overfitting**.

Dễ hiểu về **overfit (overfitting)** là khi mô hình học quá kỹ dữ liệu train, đến mức nó nhớ những chi tiết riêng của tập train, kể cả dữ liệu nhiễu. Nên khi đó thông số accuracy khi train rất cao hoặc train loss rất thấp. Nhưng khi đem model đi thử nghiệm trên những tập dữ liệu khác, accuracy lại giảm (và có thể giảm rất nhiều). Đó là lí do vì sao chúng ta cần chia dataset ra thêm 2 tập nhỏ là validation set và testing set nội bộ.

Tỉ lệ chia phổ biến là 80/10/10 (80/20 nếu bạn chỉ cần 2 bộ) hoặc 70/15/15 (70/30). Quan trọng nhất là đảm bảo tỉ lệ cat/dog trong data train và validation/testing data vẫn cân bằng, ngoài ra validation/testing data phải thực sự độc lập với data train.

## 6. Kiến trúc CNN và Giải pháp cho bài toán Phân loại Ảnh

Trong phần này, chúng ta sẽ đi sâu vào phương pháp giải quyết bài toán phân loại chó mèo (**Cats vs. Dogs Classification**). Thay vì sử dụng các thuật toán Machine Learning truyền thống (như SVM hay KNN) vốn gặp hạn chế lớn khi xử lý dữ liệu phi cấu trúc, dự án này áp dụng **Mạng Nơ-ron Tích chập (Convolutional Neural Networks - CNN)** – xương sống của thị giác máy tính hiện đại.

### 6.1. Định nghĩa Bài toán 

Bài toán được định nghĩa là **Binary Classification** (Phân loại nhị phân).
Cho tập dữ liệu $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^{N}$, trong đó:

* $x_i \in \mathbb{R}^{H \times W \times C}$: Là hình ảnh đầu vào (trong dự án này, chúng ta resize về $128 \times 128 \times 3$).
* $y_i \in \{0, 1\}$: Là nhãn (label) tương ứng (0: Mèo, 1: Chó).

<figure style="text-align: center;">
  <img src="./image/dogcat.png" 
       alt="dogcat" 
       width="999">
  <figcaption>
    <em>Cats vs. Dogs Classification </em>
  </figcaption>
</figure>
Mục tiêu là huấn luyện một hàm ánh xạ $f(x; \theta)$ (mô hình CNN với tham số $\theta$) sao cho dự đoán $\hat{y} = f(x)$ giảm thiểu hàm mất mát (**Loss Function**) trên tập dữ liệu.

### 6.2. Tại sao lại chọn CNN?

Mạng nơ-ron truyền thống (**Fully Connected Networks - MLP**) gặp hai vấn đề lớn khi xử lý ảnh:

1.  **Bùng nổ tham số:** Một ảnh màu $128 \times 128$ có $128 \times 128 \times 3 = 49,152$ điểm ảnh. Nếu dùng MLP, số lượng trọng số sẽ quá lớn, dẫn đến *Overfitting*.
2.  **Mất thông tin không gian:** Việc duỗi phẳng (flatten) ảnh thành vector 1 chiều làm mất đi mối quan hệ không gian giữa các pixel lân cận (ví dụ: mắt phải nằm gần mũi).

**CNN giải quyết tốt các vấn đề này nhờ 3 cơ chế:**

* **Local Connectivity:** Các nơ-ron chỉ kết nối với một vùng nhỏ của ảnh (Receptive Field).
* **Parameter Sharing:** Dùng chung một bộ lọc (filter) quét qua toàn bộ ảnh, giúp giảm đáng kể số lượng tham số.
* **Translation Invariance:** Khả năng nhận diện đối tượng dù nó nằm ở vị trí nào trong ảnh [1].

### 6.3. Cấu trúc chi tiết của Mô hình 

Mô hình được thiết kế theo kiến trúc **Sequential**, bao gồm hai phần chính: **Feature Extractor** (Trích xuất đặc trưng) và **Classifier** (Bộ phân loại).

#### 6.3.1. Feature Extractor (Khối Tích chập)

Khối này có nhiệm vụ chuyển đổi ảnh gốc (pixel thô) thành các đặc trưng trừu tượng (cạnh, góc, hình dạng).

##### a. Convolutional Layer (Lớp tích chập)
Đây là lớp cốt lõi. Một bộ lọc (kernel) $K$ kích thước $k \times k$ trượt qua ảnh đầu vào $I$. Giá trị tại vị trí $(i, j)$ của Feature Map đầu ra được tính bằng phép tích chập:

$$
(I * K)_{ij} = \sum_{m=0}^{k-1} \sum_{n=0}^{k-1} I(i+m, j+n) \cdot K(m, n) + b
$$

Trong dự án: Sử dụng các kernel $3 \times 3$, số lượng filter tăng dần (ví dụ: 32 $\rightarrow$ 64 $\rightarrow$ 128) để học các đặc trưng từ đơn giản đến phức tạp.

##### b. Activation Function (Hàm kích hoạt)
Sau mỗi lớp tích chập, ta áp dụng hàm phi tuyến **ReLU (Rectified Linear Unit)** để giúp mô hình học được các mối quan hệ phức tạp:

$$
f(x) = \max(0, x)
$$

ReLU giúp giải quyết vấn đề *Vanishing Gradient* (triệt tiêu đạo hàm) tốt hơn Sigmoid hay Tanh trong các mạng sâu [2].

##### c. Pooling Layer (Lớp gộp)
Sử dụng **MaxPooling** ($2 \times 2$) để giảm kích thước không gian của Feature Map đi một nửa.


* **Mục đích:** Giảm chi phí tính toán và giúp mô hình bất biến với các dịch chuyển nhỏ của vật thể.

#### 6.3.2. Classifier (Khối Phân loại)

Sau khi trích xuất đặc trưng, dữ liệu được đưa vào mạng Fully Connected để ra quyết định.

1.  **Flatten:** Duỗi tensor 3D (ví dụ $16 \times 16 \times 128$) thành vector 1D.
2.  **Dense Layers:** Các lớp ẩn kết nối đầy đủ.
3.  **Dropout:** Một kỹ thuật Regularization, ngẫu nhiên "tắt" một số nơ-ron (ví dụ 50%) trong quá trình train để ngăn chặn Overfitting [3].

#### 6.3.3. Output Layer (Đầu ra)

Dựa trên đoạn code Inference, mô hình hỗ trợ hai dạng đầu ra, nhưng tối ưu nhất cho bài toán nhị phân là sử dụng **Sigmoid**:

$$
\sigma(z) = \frac{1}{1 + e^{-z}}
$$

* Giá trị đầu ra $\hat{y} \in [0, 1]$ biểu thị xác suất ảnh là "Chó".
* Nếu $\hat{y} < 0.5 \rightarrow$ Mèo, $\hat{y} \ge 0.5 \rightarrow$ Chó.

> **Lưu ý:** Trong code deployment, chúng ta sử dụng thêm một ngưỡng tin cậy (`CONFIDENCE_THRESHOLD = 0.7`). Nếu xác suất nằm trong khoảng $(0.3, 0.7)$, hệ thống sẽ trả về **"Unknown"**. Đây là cơ chế an toàn để tránh việc mô hình "đoán mò" khi gặp dữ liệu nhiễu.

### 6.4. Hàm Mất mát và Tối ưu hóa (Loss & Optimizer)

* **Loss Function:** Sử dụng **Binary Cross-Entropy**:
    $$
    L = -\frac{1}{N} \sum_{i=1}^{N} [y_i \log(\hat{y}_i) + (1 - y_i) \log(1 - \hat{y}_i)]
    $$
    Hàm này phạt nặng các dự đoán sai lệch lớn so với nhãn thực tế.

* **Optimizer:** Sử dụng **Adam** (Adaptive Moment Estimation). Đây là thuật toán tối ưu phổ biến nhất hiện nay nhờ khả năng tự điều chỉnh learning rate cho từng tham số, giúp hội tụ nhanh hơn SGD truyền thống [4].

### 6.5. Tổng kết Kiến trúc 

Dưới đây là bảng tóm tắt kiến trúc mô hình đề xuất cho dự án (tương thích với input size 128 trong code):

| Layer (Type) | Output Shape | Param # | Chức năng |
| :--- | :--- | :--- | :--- |
| **Input** | (128, 128, 3) | 0 | Nhận ảnh RGB |
| **Conv2D + ReLU** | (126, 126, 32) | ~896 | Trích xuất đặc trưng cấp thấp |
| **MaxPooling2D** | (63, 63, 32) | 0 | Giảm chiều dữ liệu |
| **Conv2D + ReLU** | (61, 61, 64) | ~18K | Trích xuất đặc trưng trung cấp |
| **MaxPooling2D** | (30, 30, 64) | 0 | Giảm chiều dữ liệu |
| **Conv2D + ReLU** | (28, 28, 128) | ~73K | Trích xuất đặc trưng cao cấp |
| **MaxPooling2D** | (14, 14, 128) | 0 | Giảm chiều dữ liệu |
| **Flatten** | (25088) | 0 | Chuyển đổi sang vector |
| **Dense + ReLU** | (512) | ~12.8M | Học quan hệ phi tuyến |
| **Dropout (0.5)** | (512) | 0 | Chống Overfitting |
| **Dense (Output)** | (1) | 513 | Dự đoán xác suất (Sigmoid) |

## 7. Huấn Luyện và Đánh Giá CNN

**Source Code:** [Kaggle Notebook](https://www.kaggle.com/code/thanhkieuvo/conq011-cats-vs-dogs-classification-using-cnn/edit) 

### 7.1. Động Lực và Nguyên Tắc Huấn Luyện
Trong các bài toán phân loại hình ảnh—ví dụ như phân biệt giữa Chó và Mèo, chúng ta rất dễ bị đánh lừa bởi một chỉ số duy nhất: **độ chính xác trên tập huấn luyện**. Một mô hình có thể dễ dàng đạt độ chính xác 99% bằng cách đơn giản là "học vẹt" bộ dữ liệu, nhưng lại thất bại thảm hại khi gặp hình ảnh mới.
 
<figure style="text-align: center;">
  <img src="./image/generalization_vs_overfitting.png" 
       alt="Generalization vs. Overfitting" 
       width="700">
  <figcaption>
    <em>So sánh giữa Tổng quát hóa (trái) và Overfitting (phải). Mô hình tốt sẽ tìm ra ranh giới mượt mà phân tách phần lớn dữ liệu, trong khi mô hình Overfitting cố gắng "học vẹt" từng điểm mút, tạo ra đường ranh giới phức tạp và không hiệu quả.</em>
  </figcaption>  
</figure>

Do đó, nguyên tắc chủ đạo trong phương pháp huấn luyện của nhóm là:
 **"Một mô hình tốt là mô hình hội tụ ổn định và có khả năng tổng quát hóa đáng tin cậy trên dữ liệu chưa từng thấy".**
Nguyên tắc này chi phối mọi quyết định của quá trình huấn luyện, từ chiến lược đánh giá đến các kỹ thuật tối ưu hóa.
 
### 7.2. Chiến Lược Đánh Giá
Để đảm bảo mô hình học được các mẫu có ý nghĩa thay vì học nhiễu, nhóm đã triển khai 2 chiến lược động chính trong quá trình huấn luyện.

#### 7.2.1 EarlyStopping: Ngăn Chặn Overfitting Từ Trong Thiết Kế
Nhóm không dựa hoàn toàn vào một số lượng epoch cố định. Thay vào đó, nhóm sử dụng **EarlyStopping** để giám sát hàm mất mát  trên tập validation.

*   **Cơ chế:** Nếu validation loss không cải thiện trong **10 epoch liên tiếp** (patience = 10), quá trình huấn luyện sẽ dừng lại.
*   **Khôi phục:** Trọng số (weights) từ epoch tốt nhất sẽ được tự động khôi phục. Điều này quan trọng bởi nó giúp:
    1.  **Tổng quát hóa:** ngăn mạng nơ-ron trước khi nó bắt đầu "học thuộc lòng" dữ liệu huấn luyện.
    2.  **Hiệu quả:** tiết kiệm tài nguyên tính toán bằng cách tránh các chu kỳ huấn luyện không cần thiết.

#### 7.2.2 ReduceLROnPlateau: Tinh Chỉnh Thích Ứng
Việc huấn luyện mô hình giống như việc đi xuống núi. Lúc đầu, bạn bước những bước dài (learning rate lớn), nhưng khi đến gần đích (điểm cực tiểu), bạn cần những bước nhỏ và cẩn thận hơn.
 
<figure style="text-align: center;">
  <img src="./image/loss_landscape_adaptive_lr.png" 
       alt="Loss Landscape Strategy" 
       width="700">
  <figcaption>
    <em>Chiến lược "Xuống núi" với Adaptive Learning Rate. Ban đầu chúng ta đi những bước lớn (High Learning Rate) để xuống nhanh, nhưng khi gần đến đích, chúng ta cần những bước nhỏ để tinh chỉnh chính xác vào điểm cực tiểu.</em>
  </figcaption>  
</figure>


Nhóm áp dụng **ReduceLROnPlateau** để tự động giảm tốc độ học (learning rate) khi hiệu suất trên tập validation bị chững lại. Điều này cho phép bộ tối ưu hóa (optimizer):
*   Thoát khỏi các điểm cực tiểu cục bộ nông (shallow local minima).
*   Tinh chỉnh không gian tham số với độ chính xác cao.
*Về mặt thực nghiệm, đây là yếu tố then chốt để đạt được thêm 1-2% độ chính xác cuối cùng.*


### 7.3. Cấu Hình Huấn Luyện
Khả năng tái lập là nền tảng của tính toán khoa học. Dưới đây là cấu hình tiêu chuẩn nhưng mạnh mẽ được sử dụng để đạt được kết quả của chúng tôi:
| Thành phần | Lựa chọn | Lý do |
| :--- | :--- | :--- |
| **Optimizer** | RMSprop (hoặc Adam) | Xử lý mạnh mẽ các gradient thưa thớt (sparse gradients). |
| **Initial Learning Rate** | 0.001 | Điểm khởi đầu tiêu chuẩn cho tốc độ hội tụ. |
| **Loss Function** | Binary Crossentropy | Chuẩn mực toán học cho phân loại nhị phân. |
| **Metric** | Accuracy | Thước đo hiệu suất trực quan. |



### 7.4. Kết Quả Thực Nghiệm
Chiến lược đề xuất đã mang lại sự hội tụ mượt mà và ổn định. Các kết quả định lượng đã tự nói lên điều đó:
| Tập dữ liệu | Độ chính xác (Accuracy) | Loss |
| :--- | :--- | :--- |
| **Training** | **95.63%** | **0.1099** |
| **Validation** | **94.48%** | **0.1343** |
| **Testing** | **94.40%** | **0.1434** |
 
<figure style="text-align: center;">
  <img src="./image/loss.png" 
       alt="Learning Curves" 
       width="700">
  <figcaption>
    <em>Biểu đồ <strong>Learning Curves</strong> (Training vs. Validation Loss/Accuracy theo thời gian). Hai đường nên bám sát nhau, cho thấy không có hiện tượng overfitting nghiêm trọng.</em>
  </figcaption>  
</figure>

**Chú ý:** Khoảng cách nhỏ (**~1.15%**) giữa độ chính xác Training và Validation là dấu hiệu của sự **tổng quát hóa** hiệu quả. Mô hình không chỉ nhớ chó và mèo trông như thế nào; nó thực sự hiểu các đặc điểm của chúng.

### 7.6. Phân Tích Lỗi 

Để hiểu rõ hơn về các hạn chế của mô hình, chúng tôi đã thực hiện phân tích chi tiết các trường hợp dự đoán sai.

<figure style="text-align: center;">
  <img src="./image/matrix.png" 
       alt="Confusion Matrix" 
       width="700">
  <figcaption>
    <em>Ma trận nhầm lẫn (Confusion Matrix).</em>
  </figcaption>  
</figure>

Hình 4 thể hiện ma trận nhầm lẫn của mô hình. Hiện tại vẫn còn một số trường hợp sai, chủ yếu là do:
1.  **Sự tương đồng về đặc điểm:** Một số giống chó và mèo có cùng màu sắc, kích thước và hình dáng, khiến mô hình gặp khó khăn trong việc phân biệt.
2.  **Chất lượng ảnh:** Hình ảnh bị mờ, nhiễu hoặc chủ thể bị che khuất.

Hình 5 dưới đây minh họa một trường hợp cụ thể:

<figure style="text-align: center;">
  <img src="./image/classife_dog.png" 
       alt="Misclassified Dog Example" 
       width="700">
  <figcaption>
    <em>Ví dụ là Chó nhưng bị phân loại nhầm là Mèo do góc chụp hoặc đặc điểm ngoại hình không rõ ràng.</em>
  </figcaption>  
</figure>

## 8. Hướng Đi Trong Tương Lai

Mặc dù độ chính xác ~95% là rất xuất sắc, vẫn luôn có chỗ để cải thiện. Các bước tiếp theo trong lộ trình nghiên cứu của chúng tôi bao gồm:

*   **Transfer Learning:** Khởi tạo với các trọng số được huấn luyện trước từ các mô hình khổng lồ như **VGG16** hoặc **ResNet50**. Điều này có tiềm năng đẩy độ chính xác vượt qua **98%**.
*   **Fine-Tuning:** Dần dần "mở băng" (unfreezing) các lớp cao nhất của các mô hình pre-trained đó để thích nghi tốt hơn với miền dữ liệu cụ thể của chúng ta.
*   **Chiến lược Data Augmentation Nâng cao:** Áp dụng các kỹ thuật augmentation phức tạp hơn (như Mixup, Cutout) để giúp mô hình vững vàng hơn trước các trường hợp khó (như phân tích ở mục 6).


---

### 📚 Tài liệu tham khảo (References)
1. LeCun, Y., et al. (1998). "Gradient-based learning applied to document recognition." *Proceedings of the IEEE*.
2. Nair, V., & Hinton, G. E. (2010). "Rectified linear units improve restricted boltzmann machines." *ICML*.
3. Srivastava, N., et al. (2014). "Dropout: A simple way to prevent neural networks from overfitting." *JMLR*.
4. Kingma, D. P., & Ba, J. (2014). "Adam: A Method for Stochastic Optimization." *ICLR*.
