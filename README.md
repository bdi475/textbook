# BDI 475 Textbook / Lecture Notes

- Introduction to Data Analytics Applications in Business
- University of Illinois Urbana-Champaign

BDI 475 is a course offered by the Gies College of Business at the University of Illinois Urbana-Champaign. This repository contains the textbook / lecture notes for the course.

## 🖥️ Development

This repository is built using [Jupyter Book Version 2](https://github.com/jupyter-book/jupyter-book), and is hosted on GitHub Pages.

### 🛠️ Install Jupyter Book

```bash
pip install jupyter-book
```

### ▶️ Start Jupyter Book

```bash
jupyter book start
```

### 🏗️ Build the HTML Site

```bash
jupyter book build --html
```

Jupyter Book 2 runs on Node.js. The GitHub Actions workflow in `.github/workflows/deploy.yml` uses Node.js 24 (LTS) to build and deploy the site to GitHub Pages.

### 🐍 Python and Package Versions

Each lecture notebook prints the Python and package versions used to generate its outputs in a cell near the top. When you re-run a notebook to refresh its outputs, keep that cell so the stated versions always match the outputs.

## ⚖️ License

This textbook is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

### 📗 Permissions

- 🟢 Commercial use
- 🟢 Distribution
- 🟢 Modification
- 🟢 Private use

### 📘 Conditions

- 🔵 License and copyright notice
- 🔵 State changes

### 📕 Limitations

- 🔴 Liability
- 🔴 Patent use
- 🔴 Trademark use
- 🔴 Warranty

### ❗️ Commercial Use of Datasets

Some datasets referenced or used in examples throughout the textbook may be subject to separate terms of use. Certain datasets are included under educational or fair-use provisions and may not be licensed for commercial use. If you plan to use any dataset from this textbook outside an educational or instructional context - especially for commercial, client, or revenue-generating purposes - you are responsible for reviewing the original data source and verifying that your intended use complies with that source's licensing or usage restrictions. The CC BY 4.0 license for this textbook does not extend or override any third-party data licenses.
