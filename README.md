# Support Vector Machine: Decision Boundary

A short script showing how a linear SVM separates two groups of points.

It generates 40 sample points with `make_blobs`, trains `SVC(kernel='linear')`, then builds a mesh grid to plot the decision boundary, the margins and the support vectors.

```bash
pip install numpy pandas matplotlib scikit-learn
python svm_support_vector_machine_implimentation.py
```
