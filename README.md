
# 🖼️ Image Resizer Tool (Python Internship Task 7)

## 📌 Objective
A simple **Python Image Resizer Tool** that automates the process of resizing images in bulk.

## 🔧 Tools Used
- Python 3
- Pillow (PIL)

## 📦 Installation
1. Clone this repository or download the script.
2. Install Pillow library:
   ```bash
   pip install pillow
   ```

## 🚀 Usage
1. Place your images inside the `input_images` folder (create if not exists).
2. Run the script:
   ```bash
   python image_resizer.py
   ```
3. Resized images will be saved in the `resized_images` folder.

## ⚙️ Configuration
- Default resize size: **800x600**
- You can change the size in the script:
  ```python
  resize_size = (800, 600)
  ```

## 📂 Project Structure
```
.
├── image_resizer.py   # Main script
├── input_images/      # Put original images here
├── resized_images/    # Output resized images
└── README.md
```

## ✅ Outcome
- Automates bulk image resizing
- Converts multiple formats (`.jpg, .jpeg, .png, .bmp, .gif`)
- Saves time in batch image processing
