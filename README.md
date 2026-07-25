# Indonesian License Plate OCR using Visual Language Model (LM Studio)

## Deskripsi

Project ini bertujuan melakukan **Optical Character Recognition (OCR)** pada plat nomor kendaraan Indonesia menggunakan **Visual Language Model (VLM)** yang dijalankan secara lokal melalui **LM Studio** dan diintegrasikan menggunakan **Python**.

Model menerima gambar plat nomor dari dataset kemudian menghasilkan prediksi nomor plat. Hasil prediksi dibandingkan dengan ground truth menggunakan metrik **Character Error Rate (CER)**.

---

## Dataset

Dataset yang digunakan:

**Indonesian License Plate Dataset**

https://www.kaggle.com/datasets/juanthomaswijaya/indonesianlicense-plate-dataset

Gunakan folder:

```
dataset/
└── Indonesian License Plate Dataset/
    ├── images/
    │   └── test/
    └── labelswithLP/
        └── test/
```

---

## Model

Project ini menggunakan model multimodal pada LM Studio.

Contoh model:

- Qwen2.5-VL-3B-Instruct
- LLaVA
- BakLLaVA

Repository ini menggunakan:

```
Qwen2.5-VL-3B-Instruct
```

LM Studio dijalankan pada:

```
http://localhost:1234/v1
```

---

## Instalasi

Clone repository

```bash
git clone https://github.com/Ferry4222311002/CV_AAS.git
cd CV_AAS
```

Install library

```bash
pip install -r requirements.txt
```

---

## Menjalankan LM Studio

1. Install LM Studio
2. Download model VLM
3. Load model
4. Start Local Server

Pastikan endpoint:

```
http://localhost:1234/v1
```

aktif sebelum menjalankan program.

---

## Menjalankan Program

```bash
python main.py
```

atau sesuai nama file Python yang digunakan.

---

## Output

Program akan menghasilkan file

```
output/
└── prediction.csv
```

Format:

| image | ground_truth | prediction | CER_score |
|--------|--------------|------------|-----------|

Contoh:

| image | ground_truth | prediction | CER_score |
|--------|--------------|------------|-----------|
| 0001.jpg | B1234ABC | B1234ABC | 0.00 |
| 0002.jpg | D8765EF | D876SEF | 0.14 |

---

## Evaluasi

Evaluasi menggunakan Character Error Rate (CER)

```
CER = (S + D + I) / N
```

dengan:

- S = jumlah karakter salah (Substitution)
- D = jumlah karakter hilang (Deletion)
- I = jumlah karakter tambahan (Insertion)
- N = jumlah karakter ground truth

Semakin kecil nilai CER maka semakin baik performa OCR.

---

## Struktur Folder

```
CV_AAS
│
├── dataset
│   └── Indonesian License Plate Dataset
│
├── output
│   └── prediction.csv
│
├── main.py
├── requirements.txt
└── README.md
```

---

## Library

- OpenAI Python SDK
- Pillow
- pandas
- jiwer
- tqdm

---

## Referensi

LM Studio

https://lmstudio.ai/docs/python/llm-prediction/image-input

Dataset

https://www.kaggle.com/datasets/juanthomaswijaya/indonesianlicense-plate-dataset