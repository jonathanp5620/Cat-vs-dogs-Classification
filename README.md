# Cat-vs-dogs-Classification
Proyek ini dibuat untuk memenuhi submission kelas Machine Learning Dicoding.  
Model yang dibuat mampu melakukan klasifikasi gambar kucing dan anjing menggunakan TensorFlow, kemudian diekspor ke tiga format:

- SavedModel (TensorFlow)
- TFLite
- TensorFlow.js

Dataset yang digunakan: Cat vs Dogs (TFDS)
Jumlah gambar: 23.000

Daataset dibagi menjadi:

*   70% Training Set
*   15% Validation Set
*   15% Test Set

##  1. Arsitektur Model

Model menggunakan arsitektur CNN sederhana dengan beberapa lapisan:

- Conv2D → ReLU → MaxPooling
- Conv2D → ReLU → MaxPooling
- Conv2D → ReLU → MaxPooling
- Flatten
- Dense → ReLU
- Dense → Sigmoid (binary classification)

Loss function: `binary_crossentropy`  
Optimizer: `Adam`

Model dilatih dengan strategi Early Stopping dan ReduceLROnPlateau agar performa lebih stabil.

## 2. Hasil Pelatihan

- Training Accuracy: > 85%  
- Validation Accuracy: > 85%  
- Test Accuracy: > 85%

Model memenuhi kriteria ketuntasan minimal yang diminta.

## 3. Visualisasi
Notebook menampilkan grafik berikut:

*   Training vs Validation Accuracy
*   Training vs Validation Loss

## 4. Ekspor Model
Model berhasil diekspor ke dalam tiga format:
1. SavedModel (saved_model/)
Berisi:
*   saved_model.pb
*   variables/

2. TensorFlow Lite (tflite/)
Berisi
*   model.tflite
*   label.txt

3. TensorFlow.js (tfjs_model/)
Berisi:
*   model.json
*   group1-shard1of1.bin 
Seluruh file dapat digunakan untuk deploymnt pada environment masing - masing (web, mobile, edge, server).




