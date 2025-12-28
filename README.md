# 🖼️ CIFAR-10 Image Classification

A beginner-friendly deep learning project for image classification using the CIFAR-10 dataset.  This project includes implementations in **both PyTorch and TensorFlow** to help you learn and compare both frameworks.

## 📚 What You'll Learn

- How Convolutional Neural Networks (CNNs) work
- Loading and preprocessing image datasets
- Training deep learning models from scratch
- Evaluating model performance
- Visualizing results and predictions
- Comparing PyTorch vs TensorFlow

## 🎯 About CIFAR-10

CIFAR-10 is a dataset of 60,000 32x32 color images in 10 classes: 
- ✈️ Airplane
- 🚗 Automobile  
- 🐦 Bird
- 🐱 Cat
- 🦌 Deer
- 🐕 Dog
- 🐸 Frog
- 🐴 Horse
- 🚢 Ship
- 🚚 Truck

**50,000 training images + 10,000 test images**

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/naggynab/cifar10-image-classification.git
cd cifar10-image-classification
```

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Start Learning! 

**Option A: PyTorch** (Start here if new to deep learning)
```bash
jupyter lab pytorch/01_beginner_tutorial. ipynb
```

**Option B: TensorFlow**
```bash
jupyter lab tensorflow/01_beginner_tutorial.ipynb
```

## 📂 Project Structure

```
cifar10-image-classification/
├── README.md
├── requirements.txt
├── pytorch/
│   ├── 01_beginner_tutorial.ipynb    # 👈 START HERE (PyTorch)
│   ├── model.py                       # CNN architecture
│   ├── train.py                       # Training script
│   ├── evaluate. py                    # Evaluation script
│   └── utils.py                       # Helper functions
├── tensorflow/
│   ├── 01_beginner_tutorial.ipynb    # 👈 START HERE (TensorFlow)
│   ├── model.py
│   ├── train.py
│   ├── evaluate. py
│   └── utils. py
├── notebooks/
│   ├── data_exploration. ipynb        # Explore CIFAR-10 dataset
│   └── compare_frameworks.ipynb      # Compare PyTorch vs TensorFlow
└── docs/
    ├── setup_guide.md
    └── beginner_resources.md
```

## 🎓 Learning Path (Recommended Order)

1. **Start with Data Exploration**
   - Open `notebooks/data_exploration.ipynb`
   - Understand the CIFAR-10 dataset

2. **Choose a Framework**
   - PyTorch: `pytorch/01_beginner_tutorial.ipynb`
   - TensorFlow: `tensorflow/01_beginner_tutorial. ipynb`

3. **Train Your First Model**
   - Follow along with the tutorial
   - Watch your model learn! 

4. **Experiment**
   - Modify hyperparameters
   - Try different architectures
   - Compare results

5. **Compare Frameworks**
   - `notebooks/compare_frameworks.ipynb`

## 🏃 Training Models

### PyTorch
```bash
python pytorch/train.py --epochs 20 --batch-size 64 --lr 0.001
```

### TensorFlow
```bash
python tensorflow/train.py --epochs 20 --batch-size 64 --lr 0.001
```

## 📊 Expected Results

After training for 20 epochs:
- **Training Accuracy**: ~80-85%
- **Test Accuracy**: ~75-80%

## 🤝 Resources for Beginners

### Understanding CNNs
- [3Blue1Brown - Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)
- [Stanford CS231n](http://cs231n.stanford.edu/)

### PyTorch Tutorials
- [Official PyTorch Tutorials](https://pytorch.org/tutorials/)
- [PyTorch for Beginners](https://www.youtube.com/watch?v=c36lUUr864M)

### TensorFlow Tutorials
- [Official TensorFlow Tutorials](https://www.tensorflow.org/tutorials)
- [TensorFlow 2.0 Complete Course](https://www.youtube.com/watch?v=tPYj3fFJGjk)

## 🛠️ Technologies Used

- **Python 3.8+**
- **PyTorch 2.1.0** - Deep learning framework
- **TensorFlow 2.15.0** - Deep learning framework
- **NumPy** - Numerical computing
- **Matplotlib** - Visualization
- **Jupyter** - Interactive notebooks

## 📈 Next Steps

After mastering CIFAR-10:
1. Try transfer learning with pre-trained models
2. Experiment with data augmentation
3. Build a web app to deploy your model
4. Move to more complex datasets (ImageNet, etc.)

## 🙋 Getting Help

- Check `docs/beginner_resources.md` for learning materials
- See `docs/setup_guide.md` for troubleshooting
- Open an issue if you encounter problems

## 📝 License

MIT License - feel free to use this for learning!

---

**Happy Learning! 🚀**

Built with ❤️ for deep learning beginners
