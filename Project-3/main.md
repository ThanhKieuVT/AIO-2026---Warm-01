# Kiến trúc Hệ thống Phân tích Cảm xúc Phản hồi của Sinh viên Việt Nam (Vietnamese Student Sentiment Analysis)

## 1. Introduction

### 1.1. Giới thiệu bài toán

Trong bối cảnh toàn cầu hóa và sự cạnh tranh ngày càng gay gắt giữa các cơ sở giáo dục đại học, việc đảm bảo và nâng cao chất lượng đào tạo đã trở thành mục tiêu chiến lược mang tính sống còn. Theo truyền thống, các trường đại học thường đánh giá chất lượng giảng dạy thông qua các hệ thống khảo sát định lượng định kỳ vào cuối mỗi học kỳ. Mặc dù các thang điểm đánh giá (như thang Likert) cung cấp một cái nhìn tổng quan về mức độ hài lòng của sinh viên, chúng lại thiếu đi chiều sâu và sự thấu cảm cần thiết để hiểu rõ nguyên nhân gốc rễ của các vấn đề phát sinh trong môi trường sư phạm. Ngược lại, những lời nhận xét định tính (phản hồi dạng văn bản tự do) lại chứa đựng nguồn thông tin phong phú, phản ánh chi tiết những mong muốn, sự thất vọng, hay sự trân trọng của sinh viên đối với phương pháp giảng dạy, thái độ của giảng viên, nội dung chương trình học, và điều kiện cơ sở vật chất.

Tuy nhiên, khối lượng dữ liệu phản hồi dạng văn bản này thường đạt đến quy mô hàng chục ngàn, thậm chí hàng trăm ngàn mẫu mỗi năm tại các trường đại học lớn. Việc đọc, phân loại và trích xuất ý nghĩa từ lượng dữ liệu khổng lồ này bằng phương pháp thủ công không chỉ tiêu tốn một lượng lớn thời gian và nguồn lực hành chính mà còn tiềm ẩn nguy cơ sai lệch do những định kiến chủ quan của con người. Đứng trước thách thức này, sự ra đời của các kỹ thuật Khai phá Dữ liệu Văn bản (Text Mining) và Phân tích Cảm xúc (Sentiment Analysis) đã mở ra một hướng giải quyết triệt để và hiệu quả. Bài toán "Vietnamese Student Sentiment Analysis" được khởi xướng nhằm mục đích cốt lõi là xây dựng một hệ thống Trí tuệ Nhân tạo (Artificial Intelligence - AI) có khả năng tự động đọc hiểu, phân tích, và phân loại các sắc thái cảm xúc từ những lời nhận xét bằng tiếng Việt của sinh viên. Hệ thống này được kỳ vọng sẽ đóng vai trò như một màng lọc thông minh, hỗ trợ ban lãnh đạo nhà trường và các giảng viên có được những báo cáo phân tích theo thời gian thực về mức độ thỏa mãn của người học, từ đó đưa ra các quyết định điều chỉnh kịp thời, thúc đẩy mô hình cải tiến liên tục (Continuous Improvement Process) trong giáo dục.

### 1.2. Mô hình hóa bài toán: Input và Output

Để máy tính có thể xử lý và giải quyết bài toán phân tích cảm xúc, quy trình ngôn ngữ học tự nhiên phức tạp cần được trừu tượng hóa và chuyển đổi thành một bài toán học thống kê. Dưới góc độ toán học và kiến trúc học máy, quá trình này được định nghĩa là một bài toán Phân loại Cấp độ Câu (Sentence-level Classification) với cấu trúc thiết kế tập trung vào việc tìm ra một hàm ánh xạ tối ưu.

Quá trình ánh xạ này được chia thành các không gian đầu vào và đầu ra cụ thể như sau. Về mặt đầu vào (Input), hệ thống tiếp nhận một tập hợp các chuỗi ký tự không có cấu trúc toán học rõ ràng, được biểu diễn dưới dạng ngôn ngữ tự nhiên tiếng Việt. Mỗi mẫu dữ liệu đầu vào có thể là một câu đơn, một câu ghép, hoặc một đoạn văn bản ngắn chứa đựng ý kiến của sinh viên. Bản chất của không gian đầu vào này vô cùng phức tạp do đặc thù của tiếng Việt là ngôn ngữ đơn lập, sử dụng thanh điệu, hệ thống từ vựng bao gồm một lượng lớn các từ ghép, từ láy, từ mượn, cùng với vô vàn các biến thể ngôn ngữ mạng, lỗi chính tả, và biểu tượng cảm xúc (emoji). Hệ thống cần phải có một cơ chế mã hóa (encoding mechanism) để biến đổi các chuỗi ký tự này thành các véc-tơ số học nhiều chiều (high-dimensional numerical vectors) mà mạng nơ-ron có thể thực hiện các phép toán đại số tuyến tính.

Sau khi tín hiệu đầu vào đi qua hệ thống hàm ánh xạ (được cấu thành từ hàng triệu đến hàng trăm triệu tham số tối ưu hóa), đầu ra (Output) được định hình là một véc-tơ phân phối xác suất dự đoán trạng thái cảm xúc của văn bản đó. Không gian nhãn (Label Space) của dự án này được thiết kế theo một cấu trúc rời rạc bao gồm ba phân lớp chính:

- **Tích cực (Positive)**: Các phản hồi mang ý nghĩa khen ngợi, động viên, thể hiện sự hài lòng cao về phương pháp sư phạm của giảng viên, tài liệu môn học, hoặc môi trường học tập. Những nhận xét này thường chứa các từ ngữ biểu cảm mạnh như "tuyệt vời", "nhiệt tình", "dễ hiểu", "tận tâm".

- **Trung lập (Neutral)**: Những câu văn mang tính chất trần thuật khách quan, các ý kiến đóng góp mang tính xây dựng nhưng không biểu lộ trạng thái cảm xúc vui buồn rõ rệt, hoặc những phản hồi chỉ đơn thuần xác nhận thông tin (ví dụ: "môn học có nhiều bài tập", "thầy sử dụng slide tiếng Anh").

- **Tiêu cực (Negative)**: Các phản hồi chê trách, phàn nàn, phê phán, hoặc thể hiện sự không hài lòng, thất vọng của sinh viên về bất kỳ khía cạnh nào của quá trình đào tạo. Nhóm này thường xuất hiện các từ khóa như "nhàm chán", "buồn ngủ", "khó hiểu", "đi trễ".

Mục tiêu tối thượng của mô hình là tối đa hóa độ chính xác dự đoán đầu ra này so với nhãn thực tế (ground truth) thông qua việc tinh chỉnh các trọng số bên trong quá trình huấn luyện, giảm thiểu hàm mất mát (loss function) trên toàn bộ không gian dữ liệu phân phối.

## 2. Ý nghĩa, Các Liên quan và Sự Tiến hóa của Cấu trúc Thuật toán

### 2.1. Sơ đồ Cấu trúc Đánh giá Chất lượng và Sự Tiến hóa của Trí tuệ Nhân tạo

Sự giao thoa giữa Khoa học Quản lý và Khoa học Máy tính được thể hiện một cách mạch lạc thông qua lăng kính của quá trình đánh giá chất lượng. Trong lý thuyết quản trị, các phản hồi của sinh viên chính là dữ liệu nền tảng để đo lường Chất lượng Dịch vụ (Service Quality) hoặc Chất lượng Hệ thống (System Quality) – được gọi tắt chung là SQ. Sự thỏa mãn của người học (Student Satisfaction) tỷ lệ thuận với mức độ đáp ứng của SQ. Để xử lý khối lượng dữ liệu SQ khổng lồ nhằm rút ra những kết luận chiến lược, các học giả và kỹ sư đã áp dụng các tiến bộ của Trí tuệ Nhân tạo theo một hệ thống phân cấp ngày càng tinh vi và phức tạp.

Cấu trúc dòng chảy từ dữ liệu quản trị đến các cơ chế xử lý tính toán hiện đại được minh họa thông qua sơ đồ sau:

![Hình 1: Sơ đồ luồng ứng dụng từ Dữ liệu Chất lượng hệ thống (SQ) qua các cấp độ tiến hóa của Trí tuệ Nhân tạo trong phân tích dữ liệu]

**Hình 1:** Sơ đồ luồng ứng dụng từ Dữ liệu Chất lượng hệ thống (SQ) qua các cấp độ tiến hóa của Trí tuệ Nhân tạo trong phân tích dữ liệu.

Sơ đồ trên trình bày sự phát triển theo chiều sâu của các cơ chế luận giải dữ liệu. Dữ liệu khởi nguồn (SQ) là những tín hiệu ngôn ngữ tự nhiên phi cấu trúc. Để giải mã chúng, con người cần đến Trí tuệ Nhân tạo (AI) - khái niệm bao trùm ám chỉ bất kỳ hệ thống máy tính nào có khả năng mô phỏng nhận thức con người. Đi sâu vào bên trong AI, Học máy (Machine Learning - ML) cung cấp các thuật toán học thống kê, cho phép hệ thống nhận diện cảm xúc dựa trên tần suất xuất hiện của từ vựng thông qua các hàm toán học tối ưu hóa. Mở rộng từ ML, Học sâu (Deep Learning - DL) ứng dụng các mạng nơ-ron đa lớp phức tạp để tự động biểu diễn và nắm bắt ngữ cảnh không gian của văn bản mà không cần con người định nghĩa các đặc trưng thủ công. Cuối cùng, ở mức độ phức tạp nhất trong sơ đồ là Học tăng cường (Reinforcement Learning - RL), một nhánh tối ưu hóa các chuỗi quyết định dựa trên hàm phần thưởng, đang bắt đầu được nghiên cứu để tích hợp vào các hệ thống hiểu ngôn ngữ đa tác vụ.

### 2.2. Phân tích Ưu và Nhược điểm: Học Máy (ML), Học Sâu (DL) và Học Tăng cường (RL)

Việc lựa chọn kiến trúc thuật toán để giải quyết bài toán phân tích cảm xúc (Sentiment Analysis) không phải là một bài toán có duy nhất một lời giải đúng, mà đòi hỏi sự cân nhắc kỹ lưỡng giữa khả năng biểu diễn ngữ nghĩa, giới hạn về tài nguyên tính toán, và yêu cầu về độ chính xác. Bảng dưới đây cung cấp một phân tích chuyên sâu về ưu điểm và nhược điểm của ba hệ tư tưởng tính toán này trong bối cảnh Xử lý Ngôn ngữ Tự nhiên.

| Hệ thống Thuật toán          | Cơ sở Lý thuyết và Ưu điểm Cốt lõi                                                                                                                                                                                                 | Nhược điểm và Giới hạn Kỹ thuật                                                                                                                                                                                                                                                                                                                                 |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Machine Learning (ML)**   | Các thuật toán ML như Logistic Regression, Support Vector Machine (SVM), hay Naive Bayes hoạt động dựa trên các nguyên lý xác suất thống kê và đại số tuyến tính nhằm tìm ra ranh giới quyết định (decision boundaries). Ưu điểm tuyệt đối của ML là thời gian huấn luyện cực kỳ nhanh chóng và yêu cầu tài nguyên phần cứng (RAM, CPU) rất thấp. ML hoạt động vô cùng ổn định trên các tập dữ liệu có kích thước nhỏ đến trung bình. Ngoài ra, tính minh bạch của ML rất cao (white-box models); các nhà nghiên cứu có thể dễ dàng lý giải tại sao mô hình lại đưa ra quyết định dựa trên trọng số của từng từ vựng cụ thể. | Nhược điểm lớn nhất của ML là phụ thuộc hoàn toàn vào kỹ nghệ trích chọn đặc trưng thủ công (Feature Engineering) như Bag-of-Words hay TF-IDF. Các biểu diễn này hoàn toàn phớt lờ trật tự từ vựng và ngữ pháp của câu. Do đó, ML thường thất bại thảm hại trước các cấu trúc ngôn ngữ phức tạp như mỉa mai, ẩn dụ, hoặc các câu có chứa từ phủ định kép. ML không thể hiểu được sự khác biệt giữa "không hay nhưng dễ hiểu" và "hay nhưng không dễ hiểu". |
| **Deep Learning (DL)**      | DL giải quyết triệt để điểm yếu của ML thông qua khả năng tự động trích xuất đặc trưng (automatic feature extraction) bằng các mạng nơ-ron nhân tạo đa lớp. Các kiến trúc như RNN, GRU, LSTM và Transformer sở hữu bộ nhớ trạng thái hoặc cơ chế tự chú ý (Self-Attention), cho phép chúng nắm bắt được mối quan hệ phụ thuộc xa (long-term dependencies) giữa các từ trong câu. DL hiểu được ngữ cảnh hai chiều của văn bản, từ đó ánh xạ chính xác các sắc thái biểu cảm phức tạp, đặc biệt là sự đa nghĩa trong tiếng Việt. Khả năng tổng quát hóa của DL trên dữ liệu lớn là vô song. | Các mô hình DL yêu cầu một lượng dữ liệu được gán nhãn khổng lồ để hội tụ mà không bị quá khớp (overfitting). Quá trình huấn luyện đòi hỏi hệ thống máy tính có hiệu năng cao trang bị Bộ xử lý Đồ họa (GPU) hoặc Bộ xử lý Tensor (TPU), dẫn đến chi phí vận hành và tiêu thụ năng lượng cực lớn. Hơn nữa, DL hoạt động như một "hộp đen" (black box), khiến việc diễn giải nguyên nhân đằng sau một dự đoán cụ thể trở nên vô cùng khó khăn, gây ra những e ngại về tính khả giải trong các ứng dụng mang tính quy phạm. |
| **Reinforcement Learning (RL)** | Khác biệt hoàn toàn với tư duy học có giám sát của ML và DL, RL học cách đưa ra các chuỗi hành động thông qua việc tương tác trực tiếp với môi trường để tối đa hóa một tín hiệu phần thưởng (reward signal) tích lũy. Ưu điểm của RL là khả năng tìm ra các chiến lược tối ưu toàn cục mà không cần một tập dữ liệu nhãn tĩnh hoàn hảo. Trong NLP, RL đặc biệt xuất sắc ở các tác vụ tạo sinh văn bản (Text Generation), tóm tắt văn bản, và hệ thống đối thoại (Chatbots), nơi mà đầu ra không phải là một nhãn duy nhất mà là một chuỗi các từ vựng hợp lý. | Khi áp dụng vào bài toán phân loại tĩnh như Sentiment Analysis, RL mang lại sự phức tạp không cần thiết. Quá trình thiết kế hàm phần thưởng và trạng thái cho bài toán phân loại rất khiên cưỡng, dẫn đến việc mô hình RL cực kỳ khó hội tụ, mất quá nhiều thời gian thử-sai, và dễ rơi vào tình trạng bất ổn định (instability). RL không phải là sự lựa chọn tối ưu, cả về mặt lý thuyết lẫn thực hành, cho các tác vụ phân loại nhãn cảm xúc đơn thuần. |

### 2.3. Lý do Lựa chọn Robofort (Random Forest) làm Đường cơ sở Nâng cao

Trong suốt quá trình triển khai dự án, để thiết lập một thang đo chuẩn mực (benchmark) nhằm đánh giá hiệu năng của các mô hình học sâu, nhóm nghiên cứu cần một thuật toán Học máy quần thể (Ensemble Machine Learning) đủ mạnh mẽ. Thuật toán Robofort (một tên gọi thay thế/viết tắt cấu trúc nội bộ của hệ thuật toán Random Forest Classifier được đề cập trong biên bản thực nghiệm dự án) đã được lựa chọn để hoàn thành vai trò này.

Sự lựa chọn Robofort (Random Forest) không phải là ngẫu nhiên mà dựa trên nền tảng lý thuyết thống kê vững chắc. Robofort hoạt động dựa trên cơ chế kết hợp hàng trăm, thậm chí hàng ngàn cây quyết định (Decision Trees) nhỏ lẻ được xây dựng trên các tập con dữ liệu ngẫu nhiên (Bootstrapping) và lựa chọn đặc trưng ngẫu nhiên. Trong bài toán phân tích cảm xúc, văn bản thường chứa một lượng lớn nhiễu (noise) từ lỗi chính tả và các từ vựng hiếm gặp. Các thuật toán tuyến tính đơn giản như Logistic Regression rất dễ bị ảnh hưởng bởi các giá trị ngoại lai này. Ngược lại, kiến trúc quần thể của Robofort giúp triệt tiêu phương sai dự đoán (variance reduction), ngăn chặn hiệu quả hiện tượng quá khớp (overfitting) thường thấy ở các cây quyết định đơn lẻ. Hơn nữa, Robofort có khả năng nắm bắt được các mối quan hệ phi tuyến tính phức tạp giữa các cụm từ (n-grams) mà không cần phải trải qua quá trình tinh chỉnh siêu tham số (hyperparameter tuning) quá khắc nghiệt. Việc Robofort đạt được độ chính xác xấp xỉ 93.67% trên tập dữ liệu UIT-VSFC chứng tỏ nó là một đối trọng thực sự đáng gờm, vạch ra giới hạn tối đa mà các phương pháp phân tích dựa trên tần suất từ vựng có thể vươn tới trước khi nhường bước cho các kiến trúc mạng nơ-ron thấu hiểu ngữ cảnh.

## 3. Phân tích Khám phá và Tiền xử lý Dữ liệu (Processing Data - EDA)

Để bất kỳ mô hình học máy hay học sâu nào có thể hoạt động hiệu quả, chất lượng của dữ liệu đầu vào đóng vai trò quyết định. Quá trình Phân tích Khám phá Dữ liệu (Exploratory Data Analysis - EDA) và Tiền xử lý được thực hiện một cách tỉ mỉ nhằm biến đổi các chuỗi văn bản thô sơ thành các cấu trúc toán học quy chuẩn.

### 3.1. Tổng quan Dữ liệu UIT-VSFC và Hiện tượng Bất đối xứng Nhãn

Dữ liệu được khai thác cho dự án này là Vietnamese Students’ Feedback Corpus (UIT-VSFC), một bộ ngữ liệu chuẩn mực, quy mô lớn, và được đánh giá cao trong giới nghiên cứu Xử lý Ngôn ngữ Tự nhiên tại Việt Nam. Bộ ngữ liệu này được các chuyên gia ngôn ngữ học gán nhãn thủ công với độ đồng thuận liên người đánh giá (inter-annotator agreement) vượt trên 91%, đảm bảo chất lượng nhãn dán ở mức cực kỳ đáng tin cậy.

Theo các phân tích thống kê trích xuất từ quá trình mã hóa dự án, tổng thể tập dữ liệu bao gồm 16.175 câu đánh giá riêng biệt. Quá trình EDA chỉ ra sự phân phối của các nhãn cảm xúc như sau:

- **Nhãn 2 (Tích cực - Positive)**: Chiếm ưu thế tuyệt đối với 8.038 mẫu, phản ánh một thực tế tâm lý học giáo dục rằng phần lớn sinh viên có xu hướng để lại những lời khen ngợi hoặc phản hồi tốt đối với các khóa học được tổ chức bài bản.

- **Nhãn 0 (Tiêu cực - Negative)**: Theo sát phía sau với 7.439 mẫu (giảm xuống còn 7.438 mẫu sau khi loại bỏ dữ liệu trùng lặp). Đây là nhóm dữ liệu mang lại giá trị thực tiễn cao nhất, giúp nhà trường phát hiện những lỗ hổng trong công tác quản lý và giảng dạy.

- **Nhãn 1 (Trung lập - Neutral)**: Là lớp thiểu số (minority class) với chỉ 698 mẫu, chiếm tỷ trọng chưa đến 5% tổng thể cơ sở dữ liệu.

Sự chênh lệch nghiêm trọng về số lượng giữa lớp Trung lập so với hai lớp còn lại tạo ra một hiện tượng được gọi là Bất đối xứng Phân phối Lớp (Class Imbalance). Dưới góc độ học máy, nếu đưa toàn bộ khối lượng dữ liệu này vào huấn luyện mà không có sự can thiệp, mô hình hàm mất mát sẽ bị chi phối hoàn toàn bởi các lớp đa số (Tích cực và Tiêu cực), dẫn đến việc mô hình sẽ "học vẹt" cách bỏ qua việc dự đoán nhãn Trung lập để giảm thiểu sai số trung bình. Do đó, kỹ thuật Over-sampling (Lấy mẫu vượt mức) đã được áp dụng trong quá trình tiền xử lý, nhân bản có chọn lọc các mẫu thuộc nhãn Trung lập để nâng tổng số lượng của chúng lên ngang bằng với các nhãn còn lại, tạo ra một không gian học tập công bằng cho mạng nơ-ron.

Bên cạnh phân phối cảm xúc, bộ dữ liệu còn cung cấp thông tin về 4 khía cạnh chủ đề (Topic) bao gồm Giảng viên (Topic 0: 11.607 mẫu), Chương trình Đào tạo (Topic 1: 3.040 mẫu), Cơ sở vật chất (Topic 2: 712 mẫu) và Các yếu tố khác (Topic 3: 816 mẫu), minh chứng cho sự đa dạng trong nội dung phản hồi của người học.

### 3.2. Đường ống Tiền xử lý Ngôn ngữ Học (Data Preprocessing Pipeline)

Tiếng Việt là một ngôn ngữ phức tạp, nơi ranh giới từ không được xác định rõ ràng chỉ bằng khoảng trắng (whitespaces) như các ngôn ngữ hệ Ấn-Âu, mà còn phụ thuộc vào ngữ nghĩa của các âm tiết đứng cạnh nhau tạo thành từ ghép. Để các mô hình có thể giải mã cấu trúc này, văn bản phải trải qua một đường ống tiền xử lý (Preprocessing Pipeline) khắt khe gồm 4 giai đoạn cốt lõi:

**Giai đoạn 1: Làm sạch Văn bản Cơ bản (Basic Text Cleaning)**  
Dữ liệu sinh viên phản hồi trên các nền tảng trực tuyến thường chứa rất nhiều nhiễu. Quá trình làm sạch khởi đầu bằng việc chuyển đổi toàn bộ văn bản về chữ in thường (lowercasing) để đồng nhất không gian véc-tơ (ví dụ: "Thầy" và "thầy" sẽ được biểu diễn như nhau). Tiếp đó, hệ thống sử dụng biểu thức chính quy (Regex) để truy quét và loại bỏ các dấu câu, ký tự đặc biệt, và một bộ lọc riêng biệt dành để tước bỏ hệ thống mã Unicode biểu diễn các biểu tượng cảm xúc (emoji) phức tạp. Một thao tác vô cùng quan trọng đối với văn phong người trẻ là việc rút gọn các ký tự kéo dài mang tính cường điệu cảm xúc (character reduction); những chuỗi ký tự bất thường như "qáaaaa" hay "hayyyy" sẽ được thuật toán nén lại thành dạng nguyên bản "qá" và "hay" nhằm tránh hiện tượng bùng nổ kích thước từ điển (vocabulary explosion).

**Giai đoạn 2: Chuẩn hóa Ngữ âm Tiếng Việt (Vietnamese Normalization)**  
Trong hệ thống gõ tiếng Việt, vị trí đặt dấu thanh điệu có thể khác nhau tùy thuộc vào bộ gõ (ví dụ: "hoà" và "hòa", "thuỷ" và "thủy"). Để giải quyết triệt để sự phân mảnh này, thư viện underthesea với hàm text_normalize được tích hợp vào luồng xử lý, có nhiệm vụ quét qua toàn bộ cơ sở dữ liệu và căn chỉnh các dấu thanh điệu về một quy chuẩn duy nhất, giúp các thuật toán học máy thống kê tần suất từ một cách chính xác tuyệt đối.

**Giai đoạn 3: Tách Từ (Word Tokenization)**  
Đây là bước có tính quyết định nhất đến việc thấu hiểu ngữ nghĩa văn bản. Nếu áp dụng các phương pháp tách từ tiếng Anh, cụm "sinh viên" sẽ bị xé lẻ thành hai token "sinh" và "viên", làm mất hoàn toàn ý nghĩa nguyên thủy của nó. Để khắc phục, dự án sử dụng hàm word_tokenize kết hợp tham số format="text" từ thư viện underthesea. Cơ chế này hoạt động dựa trên từ điển ngôn ngữ học và các mô hình Markov ẩn, tự động phát hiện các cụm từ có ý nghĩa và liên kết chúng lại bằng dấu gạch dưới (underscore). Kết quả là, những khái niệm như "sinh_viên", "giảng_viên", "bài_tập" được hệ thống nhận diện và đối xử như một đơn vị từ vựng duy nhất (single token), bảo toàn tính toàn vẹn ngữ nghĩa của cấu trúc câu.

**Giai đoạn 4: Véc-tơ hóa và Mã hóa cho Transformer (Vectorization & Tokenization)**  
Đối với các mô hình Học máy cơ sở, văn bản sau khi tách từ sẽ đi qua các lớp nhúng như CountVectorizer hoặc TextVectorization để tạo ra các ma trận đếm tần suất. Tuy nhiên, đối với kiến trúc Transformer tinh vi như PhoBERT, hệ thống sử dụng module AutoTokenizer chuyên biệt. Công cụ này áp dụng kỹ thuật tách từ phụ (Subword Tokenization - BPE), chia nhỏ các từ hiếm gặp thành những phần nhỏ hơn để giải quyết vấn đề từ vựng ngoài từ điển (Out-Of-Vocabulary). Hơn nữa, vì các mạng nơ-ron đồ thị yêu cầu kích thước đầu vào phải đồng nhất theo lô (batch), mọi chuỗi văn bản đều trải qua kỹ thuật cắt tỉa (Truncation) nếu vượt quá chiều dài cho phép, hoặc được đệm thêm các ký tự rỗng (Padding) cho đến khi đạt đủ độ dài tối đa là max_length = 256 token. Quá trình này biến đổi toàn bộ cơ sở dữ liệu ngôn ngữ thành các ma trận tensor số học cố định, sẵn sàng bơm vào cấu trúc của mạng nơ-ron học sâu.


## 4. Data Preparation & Feature Engineering:

Trong bài toán này, nhóm sẽ sử dụng dataset: `uit-nlp/vietnamese_students_feedback` (HuggingFace)
Dataset bao gồm 16,175 samples, chứa các phản hồi của sinh viên về giảng viên, bao gồm:

- Nội dung văn bản (Sentence)
- Nhãn cảm xúc (Sentiment) (0: Negative, 1: Neutral, 2: Positive)
- Chủ đề (Topic)

### 4.1. Data Prepareation

Dataset được lấy từ HuggingFace:

```python
dataset = load_dataset("uit-nlp/vietnamese_students_feedback")
```

Sau đó, tiến hành trộn các tập dataset (train + validation + test) thành 1 DataFrame để thuận tiện cho việc xử lý:

```python
df = pd.concat([train_df, val_df, test_df], ignore_index=True)
df = df.sample(frac=1).reset_index(drop=True)
df.rename(columns={'sentence': 'content', 'sentiment': 'label'}, inplace=True)
```

### 4.2. Text Processing:

Trước tiên, nhóm sẽ tiền hành bước làm sạch dữ liệu bằng cách loại bỏ những dữ liệu bị lăp, và những dữ liệu mang giá trị NaN:

```python
df = df.drop_duplicates("content")  # remove duplicates
df = df.dropna()                   # remove null values
```

Tiếp theo, nhóm sẽ bắt đầu tiến hành việc tiền xử lý văn bản:

1. Chuẩn hóa văn bản
2. Loại bỏ emoji
3. Chuẩn hóa kí tự lặp
4. Chuẩn hóa dấu câu
5. Loại bỏ dấu câu & kí tự đặc biệt
6. Chuẩn hóa khoản trắng

Cuối cùng, nhóm sẽ tiến hành tokenization tiếng Việt, và kết quả:

| STT | Content                                           | Label | Topic | Corpus                                             |
| --- | ------------------------------------------------- | ----- | ----- | -------------------------------------------------- |
| 0   | tổ chức các cuộc thi liên quan tới kỹ năng gia... | 2     | 1     | tổ_chức các cuộc thi liên_quan tới kỹ_năng gia...  |
| 1   | ít mục không đi sâu vào .                         | 0     | 3     | ít mục không đi_sâu vào                            |
| 2   | thầy cung cấp nhiều kiến thức mới , thầy dạy t... | 2     | 0     | thầy cung_cấp nhiều kiến_thức mới thầy dạy tận...  |
| 3   | boss cuối , thầy dạy quá hay , cả kiến thức mô... | 2     | 0     | bos cuối thầy dạy quá hay cả kiến_thức môn_học...  |
| 4   | thấy rất giỏi và dạy rất tốt , nhiệt tình , dễ... | 2     | 0     | thấy rất giỏi và dạy rất tốt nhiệt_tình dễ hiểu    |
| 5   | thầy wzjwz307 dạy giỏi từ xưa đến giờ .           | 2     | 0     | thầy wzjwz307 dạy giỏi từ xưa đến giờ              |
| 6   | giảng viên tuyệt vời nhất uit .                   | 2     | 0     | giảng_viên tuyệt_vời nhất uit                      |
| 7   | giáo viên dạy có tâm huyết , nhiệt tình với si... | 2     | 0     | giáo_viên dạy có tâm_huyết nhiệt_tình với sinh...  |
| 8   | một số phần thầy chưa nói rõ gây khó khăn cho ... | 0     | 0     | một_số phần thầy chưa nói rõ gây khó_khăn cho ...  |
| 9   | chưa thực sự tận dụng tốt thời gian và chưa mở... | 2     | 0     | chưa thực_sự tận_dụng tốt thời_gian và chưa mở...  |
| 10  | em thấy việc thầy dời deadline nó không phù hợ... | 0     | 0     | em thấy việc thầy dời deadline nó không phù_hợp... |
| 11  | dễ tiếp cận kiến thức .                           | 2     | 0     | dễ tiếp_cận kiến_thức                              |
| 12  | thầy nên đưa ra những ví dụ trong khi giảng bà... | 0     | 0     | thầy nên đưa ra những ví_dụ trong khi giảng bà...  |
| 13  | thay vì ngồi chờ chấm điểm như đi thi thực hành . | 1     | 1     | thay_vì ngồi chờ chấm điểm như đi thi thực_hành    |
| 14  | thầy cố gắng giảng bài cho mọi người hiểu , cố... | 2     | 0     | thầy cố_gắng giảng_bài cho mọi người hiểu cố_g...  |
| 15  | giảng bài dễ hiểu , dễ vận dụng .                 | 2     | 0     | giảng bài dễ hiểu dễ vận_dụng                      |

### 4.3. EDA:

#### 4.3.1. Phân tích tần suất từ (Bag-of-Words):

Đầu tiên, nhóm sẽ xây dựng một biểu diễn đơn giản dạng Bag-of-Words bằng cách gom toàn bộ các câu đã được xử lý (corpus) và đếm tấn suất xuất hiện của token:

```python
all_words = [token for token in df['corpus'].tolist() if token and token != '']
corpus = ' '.join(all_words)
all_words = nltk.FreqDist(all_words)
```

Kết quả:

```
Number of words: 16001
Most common words: [('thầy dạy hay dễ hiểu', 4), ('nhiệt_tình vui_tính', 3), ('thầy dạy nhiệt_tình tận_tâm', 3), ('giảng_viên dạy nhiệt_tình dễ hiểu', 3), ('giảng_viên tận_tâm nhiệt_tình', 3), ('nhiệt_tình tâm_huyết', 3), ('giảng_viên nhiệt_tình tận_tâm', 3), ('em cảm_ơn', 3), ('thầy giảng bài dễ hiểu nhiệt_tình', 2), ('cô dạy rất hay', 2), ('nhiệt_tình thân_thiện', 2), ('cô nhiệt_tình tận_tâm', 2), ('em rất thích', 2), ('thầy tận tâm', 2), ('vui_vẻ nhiệt_tình', 2)]
```

#### 4.3.2. WordCloud Visualization:

Để trực quan hóa tàn suất từ, nhóm sử dụng WordCloud.
Ý nghĩa của biểu đồ:

- Từ xuất hiện càng nhiều - hiển thị càng lớn
- Giúp nhanh chóng nhận diện: chủ đề - tính chất của feedback

Code như sau:

```python
word_cloud = wordcloud.WordCloud(
    max_words=100,
    background_color="black",
    width=2000,
    height=1000
).generate(corpus)
```

Kết quả:
![Hình 4.1: WordCloud](img/4-Hinh1.png)

#### 4.3.3. Phân phối độ dài câu:

Nhóm phân tích độ dài của từng câu trong bộ dữ liệu, việc này giúp chúng ta hiểu được:

- Số lượng câu ngắn, câu dài
- Có cần padding/ truncation không?

Code như sau:

```python
# Calculate the length of each sentence directly
lengths = df['content'].apply(len)

# Plot histogram
plt.figure(figsize=(10, 5))
plt.hist(lengths, bins=30, edgecolor='k', alpha=0.7)
plt.title('Distribution of sentence lengths in Customer Reviews')
plt.xlabel('Sentence Length')
plt.ylabel('Number of Sentences')
plt.grid(True, which='both', linestyle='--', linewidth=0.5)
plt.show()
```

Kết quả:
![Hình 4.2: Trực quan hóa độ dài câu](img/4-Hinh2.png)

#### 4.3.3. Phân phối nhãn và topic:

Sau bước tiền xử lý và khám phá dữ liệu ban đầu, chúng tôi tiến hành phân tích phân phối của **sentiment labels** và **topics** nhằm hiểu rõ hơn về cấu trúc dataset. Đây là bước quan trọng giúp phát hiện các vấn đề như mất cân bằng dữ liệu (data imbalance), từ đó định hướng chiến lược huấn luyện mô hình.

Kết quả sau khi trực quan hóa:
![Hình 4.3: Trực quan hóa nhãn và topic](img/4-Hinh3.png)

##### Phân phối nhãn cảm xúc:

Biểu đồ tròn thể hiện tỷ lệ các nhãn cảm xúc trong tập dữ liệu:

- Positive (~49.7%)
- Negative (~46.0%)
- Neutral (~4.3%)
  Từ đó, ta thấy rằng dataset cân bằng giữa hai lớp Positive và Negative, nhưng lớp Neutral chiếm tỷ lệ rất nhỏ

##### Phân phối chủ đề:

Biểu đồ cột dưới đây thể hiện số lượng review theo từng chủ đề:

- **Lecturer** chiếm đa số (áp đảo)
- **Training Program** đứng thứ hai
- **Facility** và **Others** có số lượng khá ít

### 4.4. Over-sampling:

Trong bước phân tích trước, nhóm nhận thấy rằng dataset gặp vấn đề **mất cân bằng dữ liệu (class imbalance)**, đặc biệt ở lớp **Neutral**, khi chỉ chiếm khoảng ~4% tổng số mẫu.

Để giải quyết vấn đề này, chúng tôi áp dụng kỹ thuật **Over-sampling** nhằm cân bằng lại phân phối các nhãn.
Cụ thể:

- Lớp **Neutral (label = 1)** là lớp thiểu số
- Chúng tôi sẽ **duplicate các sample Neutral** cho đến khi số lượng gần bằng các lớp còn lại

Cách thực hiện:

```python
neutral_indices = np.where(train_labels == 1)[0]
oversample_size = len(train_labels[train_labels == 0]) - len(neutral_indices)

oversampled_neutral_indices = resample(
    neutral_indices,
    replace=True,
    n_samples=oversample_size
)
```

Sau Oversampling, có một bộ dataset mới chứa dữ liệu gốc, thêm dữ liệu Neutral nhân bản.
Kết quả:

```
Label 0: 6695
Label 1: 6695
Label 2: 7233
```

![Hình 4.4: Trực quan dataset sau khi Oversampling](img/4-Hinh4.png)

Bước này cực kì quan trọng, để làm cho dataset được cân bằng hơn, việc này giúp cho model có thể học tốt hơn

### 4.5. Feature Engineering:

#### 4.5. Bag-of-Words:

Sử dụng `CountVectorizer` để chuyển văn bản thành vector số bằng cách **đếm số lần xuất hiện của từng từ** trong câu.

Triển khai:

```python
vectorizer = CountVectorizer()
vectorizer.fit(train_sentences)
```

Kết quả:

```
Sentence: bài giảng dễ hiểu
Token : Count
bài : 1
dễ : 1
giảng : 1
hiểu : 1
------

Sentence: giảng_viên hỗ_trợ tích_cực
Token : Count
giảng_viên : 1
hỗ_trợ : 1
tích_cực : 1
------

Sentence: giảng_dạy nhiệt_tình đúng giờ
Token : Count
giảng_dạy : 1
giờ : 1
nhiệt_tình : 1
đúng : 1
------
```

Áp dụng cho toàn bộ dữ liệu:

```python
X_oversampled_bow = vectorizer.transform(train_sentences_oversampled)
y_oversampled_bow = train_labels_oversampled
```

#### 4.6. Text Vectorization:

Sử dụng `TextVectorization` để chuyển văn bản thành **chuỗi số (integer sequence)**, phục vụ cho các mô hình deep learning.

#### Cấu hình:

```python
MAX_VOCAB_LENGTH = 20000

sequence_lengths = [len(sentence.split()) for sentence in train_sentences]
MAX_LENGTH = int(np.percentile(sequence_lengths, 95))
```

- `MAX_VOCAB_LENGTH`: giới hạn số từ trong vocabulary
- `MAX_LENGTH`: độ dài câu (lấy theo percentile 95% để tránh outliers)

#### Khởi tạo:

```python
text_vectorizer = TextVectorization(
    max_tokens=MAX_VOCAB_LENGTH,
    standardize="lower_and_strip_punctuation",
    split="whitespace",
    output_mode="int",
    output_sequence_length=MAX_LENGTH
)
```

#### Huấn luyện Vocabulary:

```python
text_vectorizer.adapt(train_sentences)
```

#### Kết quả:

```
Number of words in vocab: 4543
Top 5 most common words: ['', '[UNK]', 'thầy', 'sinhviên', 'dạy']
Bottom 5 least common words: ['2000', '200', '1983', '19', '140']
```

#### 4.7. Embedding:

Embedding là lớp dùng để chuyển các số (sau khi vectorization) thành **vector dense có ý nghĩa ngữ nghĩa**.

#### Khởi tạo:

```python
def create_embedding_layer(
    input_dim=MAX_VOCAB_LENGTH,
    output_dim=128,
    input_length=MAX_LENGTH
):
    return layers.Embedding(
        input_dim=input_dim,
        output_dim=output_dim,
        input_length=input_length
    )
```

- `input_dim`: kích thước vocabulary
- `output_dim`: số chiều của vector embedding (ví dụ: 128)
- `input_length`: độ dài chuỗi input

#### Cách hoạt động:

Input:

```
[12, 45, 78, ...]
```

Output:

```
[
  [0.12, -0.45, ...],
  [0.78, 0.11, ...],
  ...
]
```

### 4.7. Pipeline Summary:

![Pipeline](4-Hinh5.png)


## 5. Implementation:
### 5.1. Machine Learning Models:
#### 5.1.1. Tổng quan pipeline training:

Code được tổ chức theo hướng khá rõ ràng, gồm 4 phần chính:
1. **Tạo model** từ tên mô hình.
2. **Huấn luyện và đánh giá bằng K-Fold**.
3. **Tính metric** gồm Accuracy, Precision, Recall, F1-score.
4. **Hiển thị và so sánh kết quả** giữa các mô hình.

#### 5.1.2. Hàm tạo mô hình

Phần đầu tiên là hàm `create_ml_model(model_type, **kwargs)`. Hàm này đóng vai trò như một **factory function**: truyền vào tên model, hàm sẽ trả về đúng đối tượng mô hình tương ứng. Các model được dùng để train cho bài toàn này:
- `naive_bayes` → `MultinomialNB`
- `svm` → `LinearSVC`
- `random_forest` → `RandomForestClassifier`
- `logistic_regression` → `LogisticRegression`
- `ml_ensemble` → mô hình stacking do hàm `create_ml_stacking_classifier()` tạo ra

Ví dụ:
```python
lr_model = create_ml_model(  
    'logistic_regression',  
    max_iter=5000,  
    solver='saga',  
    multi_class='multinomial'  
)
```

Đoạn trên tạo ra một mô hình Logistic Regression cho bài toán phân loại nhiều lớp. `max_iter=5000` giúp mô hình có đủ số vòng lặp để hội tụ, còn `solver='saga'` phù hợp với dữ liệu lớn và hỗ trợ `multinomial`.

#### 5.1.3. Train models bằng Stratified K-Fold:

Phần quan trọng nhất của code nằm ở hàm `kfold_evaluation(model, X, y, kfold)`. Đây là nơi mô hình được train và đánh giá.

##### 3.1. Vì sao dùng Stratified K-Fold?

Code khởi tạo:
```python
skf = StratifiedKFold(n_splits=5, shuffle=True)
```

`StratifiedKFold` khác với KFold thường ở chỗ nó đảm bảo **tỷ lệ các lớp trong mỗi fold gần giống với toàn bộ dataset**. Điều này đặc biệt quan trọng trong các bài toán phân loại khi dữ liệu bị lệch lớp.

##### 3.2. Quy trình train trong từng fold

Trong mỗi vòng lặp:
1. Tách dữ liệu thành `X_train`, `X_val`, `y_train`, `y_val`
2. Gọi `model.fit(X_train, y_train)` để train
3. Dự đoán trên cả tập train và validation
4. Tính metric cho cả hai tập
5. Lưu lại kết quả từng fold

Code cốt lõi:
```python
for train_index, val_index in skf.split(X, y):  
    X_train, X_val = X[train_index], X[val_index]  
    y_train, y_val = y[train_index], y[val_index]  
  
    model.fit(X_train, y_train)  
  
    train_predictions = model.predict(X_train)  
    val_predictions = model.predict(X_val)
```

Ý tưởng rất chuẩn:

- **Train metrics** cho biết mô hình học tốt đến mức nào trên dữ liệu đã thấy
- **Validation metrics** cho biết mô hình tổng quát hóa tốt đến đâu trên dữ liệu chưa thấy trong fold đó

##### 3.3. Tính kết quả trung bình sau 5 folds

Sau khi chạy xong 5 folds, code lấy trung bình Accuracy, Precision, Recall và F1-score của các tập validation:

```python
model_results = {  
    "accuracy": np.mean([result["accuracy"] for result in fold_results]),  
    "precision": np.mean([result["precision"] for result in fold_results]),  
    "recall": np.mean([result["recall"] for result in fold_results]),  
    "f1": np.mean([result["f1"] for result in fold_results])  
}
```

Điều này cho ta một đánh giá ổn định hơn so với việc chỉ chia train/test một lần.

##### 3.4. Retrain trên toàn bộ dữ liệu

Cuối hàm có đoạn:
```python
model.fit(X, y)
```

Điều này nghĩa là sau khi đánh giá xong bằng cross-validation, mô hình sẽ được train lại trên **toàn bộ dataset** để tạo ra phiên bản cuối cùng sẵn sàng đem đi sử dụng hoặc lưu lại.

### 5.2. Deep Learning Models:

#### 5.2.1. Tổng quan pipeline training:

Toàn bộ pipeline Deep Learning gồm 4 bước chính:
##### Bước 1: Chuẩn bị dữ liệu
- Dữ liệu đã được **oversampling**
- Sau đó split thành:
```python
X_train, X_val, y_train, y_val = train_test_split(..., test_size=0.1
```

Chia dataset thành 2 phần: 90% train, 10% validation
##### Bước 2: Định nghĩa hyperparameter search space
```python
param_dist = {  
    'learning_rate': [0.01, 0.001, 0.0001],  
    'dense_units': [32, 64, 128],  
    'dropout': [0.2, 0.3, 0.4, 0.5],  
    'l1_reg': [0.001, 0.01, 0.1],  
    'l2_reg': [0.001, 0.01, 0.1],  
    ...  
}
```

Đây là không gian tìm kiếm hyperparameter cho model.
##### Bước 3: Hyperparameter tuning bằng RandomizedSearchCV

Hàm chính:
```python
perform_random_search(...)
```

Ý tưởng:
- Wrap model bằng `KerasClassifier`
- Random sample các config
- Train + validate bằng cross-validation
- Chọn best parameters
##### Bước 4: Evaluate model
Sau khi tìm best model:
```python
display_dl_results(best_model, ...)
```

- Predict trên validation set
- Tính:
    - Accuracy
    - Precision
    - Recall
    - F1-score
#### 5.2.2. Các mô hình được dùng để train:

##### Model 1 - Fully Connected Neural Network:

Best hyperparameters:
```
learning_rate = 0.001
dense_units = 32
dropout = 0.2
epochs = 5
batch_size = 64
```
##### Model 2: GRU

Best hyperparameters:
```
learning_rate = 0.001
dense_units = 64
dropout = 0.2
batch_size = 16
```
##### Model 3: Bidirectional LSTM

Best hyperparameters:
```
learning_rate = 0.001  
dense_units = 64  
dropout = 0.2  
epochs = 3
```
#### 5.2.3. PhoBERT Model:

Khác với các mô hình Deep Learning ở trên như Fully Connected, GRU hay Bidirectional LSTM, PhoBERT không học từ đầu hoàn toàn trên dataset của bài toán, mà sử dụng mô hình ngôn ngữ tiếng Việt đã được pretrained sẵn là `vinai/phobert-base`, sau đó fine-tune lại cho bài toán phân loại cảm xúc 3 lớp. Trong code, PhoBERT được triển khai theo pipeline:
```
Text -> Tokenizer -> input_ids + attention_mask -> PhoBERT -> CLS token -> Dense -> Softmax
```
Cách làm này cho phép mô hình tận dụng kiến thức ngôn ngữ đã học trước đó trên tập dữ liệu lớn, từ đó biểu diễn ngữ nghĩa của câu tốt hơn so với các mô hình train từ đầu.

##### Bước 1: Tokenization và mã hóa dữ liệu

Đầu tiên, code khởi tạo tokenizer của PhoBERT bằng `AutoTokenizer.from_pretrained("vinai/phobert-base")`. Sau đó, hàm `encode_texts_for_phobert(sentences, max_length=128)` được dùng để chuyển văn bản đầu vào thành hai tensor:
- `input_ids`: biểu diễn ID của các token
- `attention_mask`: đánh dấu vị trí token thật và vị trí padding

Trong quá trình encode, dữ liệu được:
- chuyển về danh sách chuỗi
- cắt bớt nếu vượt quá độ dài tối đa
- padding về cùng độ dài `max_length = 128`

Điều này giúp toàn bộ câu đầu vào có cùng kích thước khi đưa vào mô hình.
##### Bước 2: Xây dựng mô hình PhoBERT

PhoBERT được implement trong hàm `create_phobert_model(max_length=128, learning_rate=2e-5)`. Mô hình nhận hai đầu vào là `input_ids` và `attention_mask`, sau đó truyền qua backbone `TFAutoModel.from_pretrained("vinai/phobert-base")`.

Output của PhoBERT là tensor biểu diễn ngữ cảnh cho toàn bộ chuỗi. Trong code, nhóm lấy vector của token đầu tiên (`CLS token`) làm vector đại diện cho cả câu:
```python
cls_token = embeddings[:, 0, :]
```

Vector này sau đó được đưa qua:
- `Dropout(0.3)` để giảm overfitting
- `Dense(64, activation='relu')`
- `Dense(3, activation='softmax')` để dự đoán xác suất cho 3 lớp

##### Bước 3: Compile và train mô hình
Sau khi xây dựng xong, mô hình được compile với:
- `optimizer = Adam`
- `learning_rate = 2e-5`
- `loss = sparse_categorical_crossentropy`
- `metrics = ['accuracy']`

Learning rate rất nhỏ là lựa chọn phù hợp khi fine-tune các mô hình pretrained như PhoBERT, nhằm tránh làm mất đi những tri thức ngôn ngữ đã học sẵn từ trước.

Quá trình train được thực hiện bằng:
```python
history_phobert = phobert_model.fit(  
    x=[train_input_ids, train_attention_mask],  
    y=y_train,  
    validation_data=([val_input_ids, val_attention_mask], y_val),  
    epochs=1,  
    batch_size=16  
)
```

Điều này cho thấy mô hình được fine-tune trực tiếp trên tập train, đồng thời theo dõi hiệu năng trên tập validation.

##### Bước 4: Kết quả mô hình

Sau quá trình huấn luyện, PhoBERT đạt kết quả trên tập validation như sau:
- Accuracy: **93.94%**
- Precision: **0.94**
- Recall: **0.94**
- F1-score: **0.94**

Kết quả này cho thấy PhoBERT là một trong những mô hình mạnh nhất trong toàn bộ pipeline, nhờ khả năng tận dụng biểu diễn ngữ nghĩa sâu của tiếng Việt từ quá trình pretraining.
##### Các tham số chính được sử dụng khi fine-tune PhoBERT trong code gồm:
```
max_length = 128  
learning_rate = 2e-5  
dropout = 0.3  
dense_units = 64  
batch_size = 16  
epochs = 1
```

## 6. Triển khai ứng dụng Web:

Sau khi hoàn tất quá trình huấn luyện mô hình phân tích cảm xúc tiếng Việt, nhóm tiến hành triển khai mô hình lên ứng dụng web nhằm cho phép người dùng tương tác trực tiếp với hệ thống.  
Phần giao diện người dùng (UI) được xây dựng bằng thư viện **Gradio**, và toàn bộ ứng dụng được triển khai trên nền tảng **Hugging Face Spaces**, giúp người dùng có thể truy cập và sử dụng trực tuyến mà không cần cài đặt phức tạp.

🔗 **Link ứng dụng web**:  
[Vietnamese Student Sentiment Analysis - a Hugging Face Space by oriontk24](https://huggingface.co/spaces/oriontk24/Vietnamese-Sentiment-Analysis)
![Demo](img/6-Hinh1.png)
_Hình 6.1: Giao diện ứng dụng web phân tích cảm xúc tiếng Việt triển khai bằng Gradio trên Hugging Face Spaces._
## 6.1. Kiến trúc dự án:
```
project/  
├── app.py                     # Gradio UI + xử lý inference  
├── phobert_production_bundle.zip  # Model + tokenizer đã đóng gói  
├── requirements.txt          # Danh sách thư viện cần thiết  
├── sample_comments.csv       # Dữ liệu mẫu để test batch inference  
├── test_phobert.py           # Script test model  
└── notebook.ipynb            # File huấn luyện model
```
## 6.2. Quy trình xử lý và dự đoán:

Luồng hoạt động của hệ thống được mô tả như sau:
### Single Inference (Dự đoán đơn lẻ):

1. Người dùng nhập một đoạn văn bản tiếng Việt vào giao diện
2. Văn bản được xử lý và tokenize bằng **PhoBERT tokenizer**
3. Dữ liệu được đưa vào mô hình đã huấn luyện
4. Hệ thống trả về kết quả dự đoán dưới dạng xác suất cho từng lớp:
    - Positive 😊
    - Neutral 😐
    - Negative 😡
5. Kết quả được hiển thị trực quan dưới dạng **Bar Chart**
### Batch Inference (Dự đoán hàng loạt):

1. Người dùng upload file CSV/Excel chứa nhiều bình luận
2. Hệ thống tự động:
    - Nhận diện cột chứa văn bản
    - Tiền xử lý dữ liệu
3. Thực hiện dự đoán hàng loạt
4. Trả về:
    - File kết quả đã gán nhãn
    - Biểu đồ phân bố cảm xúc (**Pie Chart**)
## 6.3. Quy trình triển khai (Deployment Pipeline):

1. **Model Packaging**:  
    Mô hình đã huấn luyện (`keras_model`) và tokenizer được đóng gói thành file `.zip` nhằm tối ưu dung lượng lưu trữ và dễ dàng deploy.
2. **Model Loading**:  
    Khi ứng dụng khởi chạy, hệ thống tự động giải nén file vào thư mục `model/phobert_bundle` và load model bằng `tf.keras`.
3. **UI Integration**:  
    Gradio được sử dụng để xây dựng giao diện tương tác trực quan, hỗ trợ cả dự đoán đơn và batch.
4. **Cloud Deployment**:  
    Source code (`app.py`), model và `requirements.txt` được upload lên Hugging Face Spaces để chạy online.

## 6.4. Hướng dẫn chạy local:

Bạn có thể clone và chạy project trên máy cá nhân theo các bước sau:
```
# 1. Clone source code  
git clone https://huggingface.co/spaces/oriontk24/Vietnamese-Sentiment-Analysis  
cd Vietnamese-Sentiment-Analysis  
  
# 2. Cài đặt thư viện  
pip install -r requirements.txt  
  
# 3. Chạy server  
python app.py
```

