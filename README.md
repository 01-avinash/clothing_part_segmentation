# 👗 Clothing Part Segmentation System

A **Clothing Part Segmentation System** built in **Google Colab** using **PyTorch** and **Hugging Face Transformers**.  
This system can detect and segment **upper wear, lower wear, and full dresses** from images of people using the **SegFormer (B2)** semantic segmentation model.

---

## 🚀 Features
- 🖼 Upload any image containing a person and process it in real-time.
- 🤖 Segment specific clothing parts: Upper Wear, Lower Wear, Full Dress.
- 🎨 Apply smart **background blur** or selective masking for clean visual output.
- 💾 Save the segmented output with a single click.
- 🧩 Interactive UI in Colab using **ipywidgets**.

---

## 🧠 Tech Stack
- **Python**  
- **PyTorch**  
- **Transformers (Hugging Face)**  
- **SegFormer (B2)** for clothing segmentation  
- **NumPy, PIL, Matplotlib**  
- **Google Colab + ipywidgets** for UI

---

## 📂 Installation / Setup
1. Clone this repository:
```bash
git clone <your-repo-url>
cd clothing-part-segmentation


Open Clothing_Segmentation.ipynb in Google Colab.

Run the notebook cells sequentially.

All dependencies are available in Colab by default. If running locally, install:

pip install torch torchvision transformers pillow matplotlib ipywidgets

## 🖼 Usage

Upload an image containing a person.

Select the clothing part from the dropdown:

Upper Wear

Lower Wear

Full Dress

Click Run Segmentation → preview appears side by side.

Click Save Result to download the output image.

## 📌 How It Works

Uses SegFormer B2 model fine-tuned for clothing segmentation.

Generates segmentation logits → upsampled to match original image size.

Creates masks for selected clothing categories:

Upper Wear: shirts, jackets, tops

Lower Wear: pants, skirts, shorts

Full Dress: dresses, gowns, one-piece outfits

Applies mask to image and optionally blurs the background for a clean result.

🌟 Example     Output
  Original	  Segmented

	
## 🔮 Future Improvements

Integrate virtual try-on systems.

Extend segmentation to accessories & footwear.

Build a web-based UI using Streamlit or Gradio.
