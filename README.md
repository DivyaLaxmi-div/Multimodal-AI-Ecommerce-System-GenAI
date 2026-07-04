# 🛍️ AI Product Intelligence System

> A multimodal AI-powered fashion e-commerce intelligence system built using **OpenAI CLIP**, **FAISS**, and **PyTorch**.

This project demonstrates how modern Vision-Language Models (VLMs) can solve multiple real-world e-commerce problems using a shared embedding space. The system leverages **OpenAI CLIP** to understand both images and natural language without task-specific training.

---

## 📌 Project Overview

The project consists of three AI-powered tasks built on a common CLIP embedding pipeline:

### 1️⃣ Smart Product Recommendation Engine

Recommend visually and semantically complementary fashion products using CLIP image embeddings and cosine similarity.

**Example**

* Input: Black Casual Shoes
* Output: Matching Shirts, Jeans, Shorts, etc.

---

### 2️⃣ Unique Product Catalog Creation

Detect and remove near-duplicate products from a fashion catalog using CLIP embeddings, FAISS similarity search, and Union-Find clustering.

**Result**

* Original Products: **1000**
* Unique Products: **597**
* Duplicate Products Removed: **403**
* Catalog Reduction: **40.3%**

---

### 3️⃣ Reverse Product Search

Retrieve relevant fashion products directly from natural language queries using CLIP's shared image-text embedding space.

**Example Queries**

* blue casual shirt
* white sneakers
* floral summer dress women
* black formal trousers

---

# 🏗️ System Architecture

```
                  Fashion Dataset
                        │
                        ▼
              Image Preprocessing
                        │
                        ▼
          OpenAI CLIP Image Encoder
                        │
               512-D Image Embeddings
                        │
            ┌───────────┼────────────┐
            │           │            │
            ▼           ▼            ▼
     Recommendation  Deduplication  Reverse Search
       Engine          Pipeline      (Text → Image)
            │           │            │
            ▼           ▼            ▼
      Cosine Similarity FAISS + DSU  CLIP Text Encoder
```

---

# 🚀 Technologies Used

* Python
* PyTorch
* OpenAI CLIP (ViT-B/32)
* FAISS
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Pillow
* Google Colab

---

# 📂 Repository Structure

```
AI_Product_Intelligence_System/
│
├── README.md
├── AI_Product_Intelligence_Report.pdf
├── AI_Product_Intelligence_System.ipynb
│
└── screenshots/
    ├── task1_output.png
    ├── task2_output.png
    ├── task3_output.png
    ├── architecture.png
    └── ...
```

---

# 📊 Key Results

| Task                  | Outcome                                                                     |
| --------------------- | --------------------------------------------------------------------------- |
| Smart Recommendation  | High-confidence complementary product recommendations using CLIP embeddings |
| Catalog Deduplication | Reduced 1000 products to **597** unique products                            |
| Reverse Search        | Zero-shot text-to-image retrieval using CLIP and FAISS                      |

---

# 💡 Key Features

* Multimodal AI using OpenAI CLIP
* Shared image-text embedding space
* Complement-aware product recommendations
* Near-duplicate catalog detection
* Natural language product search
* Fast similarity search using FAISS
* Modular and scalable architecture
* Real-world e-commerce use case

---

# 📷 Sample Outputs

The repository includes screenshots demonstrating:

* Smart Product Recommendations
* Duplicate Product Detection
* Reverse Product Search Results
* Similarity Analysis
* System Outputs

---

# 📖 Documentation

A detailed technical report explaining:

* Problem Statement
* Dataset
* Methodology
* Model Architecture
* Task-wise Implementation
* Results
* Observations
* Conclusion

is included in this repository.

---

# 🎯 Future Improvements

* Fine-tune CLIP on fashion-specific datasets
* Personalized recommendations using user interaction history
* Hybrid recommendation system (Visual + Collaborative Filtering)
* Real-time deployment with FastAPI
* Scalable FAISS indexes (IVF / HNSW)
* Multilingual product search
* Image-to-image product retrieval

---

# 👩‍💻 Author

**Divya Laxmi Routhu**

Machine Learning | Deep Learning | Computer Vision | Generative AI Enthusiast

---

⭐ If you found this project interesting, consider giving this repository a star.
