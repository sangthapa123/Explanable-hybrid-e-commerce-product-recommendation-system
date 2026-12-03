# Dataset Access and Setup Instructions

The datasets used by the **Development of an Explainable Hybrid E-Commerce Product Recommendation System** notebook are available from the links below.

The dataset files could not be uploaded directly to the GitHub repository because of file-size or upload restrictions. They can be accessed and downloaded from their online sources instead.

## 1. Video Games reviews dataset

**Dataset webpage (Kaggle):**  
https://www.kaggle.com/code/idrimadrid/projet-text-mining-amazon-reviews/output

**Direct download (UCSD):**  
https://jmcauley.ucsd.edu/data/amazon_v2/categoryFilesSmall/Video_Games_5.json.gz

**Required filename:** `Video_Games_5.json.gz`

## 2. Video Games product metadata

**Direct download (UCSD):**  
https://jmcauley.ucsd.edu/data/amazon_v2/metaFiles2/meta_Video_Games.json.gz

**Required filename:** `meta_Video_Games.json.gz`

## 3. Required folder arrangement

Download both `.json.gz` files and place them in the **same folder as the Jupyter Notebook (`.ipynb`)**.

The folder should be arranged as follows:

```text
Project/
├── Development_of_an_Explainable_Hybrid_E-Commerce_Product_Recommendation_System.ipynb
├── Video_Games_5.json.gz
├── meta_Video_Games.json.gz
└── README_Dataset_Access.md
```

Keep the downloaded files in their compressed `.json.gz` format. Do not rename or extract them unless the notebook code is changed to use different filenames or paths.

## 4. Running the notebook

After downloading and placing both files in the notebook folder:

1. Open the Jupyter Notebook.
2. Make sure the notebook is running with the project folder as its working directory.
3. Run the notebook cells in order.

The notebook expects both dataset files to be available locally with the exact filenames shown above. If either file is missing, stored in a different folder, or renamed, the dataset-loading cells may return a file-not-found error.

## 5. Note for users and assessors

The dataset files are not included in this GitHub repository because of upload limitations. They are available through the external links above. Download both files and place them beside the `.ipynb` file before running the notebook.
