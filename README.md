# Wine Quality Data Analysis: A Quick Look

Hey there! This is a little data science project where I dive into the world of wine. Using the [Wine Quality Dataset from the UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/186/wine+quality), I wanted to see if I could figure out what makes a good wine just by looking at its chemical properties.

### What's Inside

The `wine.ipynb` notebook is where all the magic happens. I've broken down my analysis into a few key parts:

* **Initial Data Dive:** First, I loaded both the red and white wine data to get a feel for the numbers and see what I was working with.

* **Visualizing the Data:** I used some simple plots like histograms and scatterplots to visualize the data. It was really cool to see how the different chemical properties related to each other.

* **The Big Question: What Affects Quality?** The core of the analysis focuses on finding out what really matters for wine quality. The biggest takeaway? It seems that **alcohol content** is a pretty strong indicator of a wine's quality.

* **Red vs. White:** I compared the findings for both types of wine and found that the relationship between alcohol content and quality is even stronger for red wines.

### How to Run This Yourself

Want to explore the data on your own? It's easy!

1.  First, grab a copy of this repository by cloning it.

2.  Make sure you have a Python environment set up with Jupyter Notebook and the necessary libraries installed. You can get them all with one simple command:

    ```
    pip install pandas matplotlib seaborn
    ```

3.  You'll need the datasets, so go ahead and download the `winequality-red.csv` and `winequality-white.csv` files from the UCI link above.

4.  Create a new directory named `data/` inside the repository, and then place the downloaded `.csv` files inside it.

5.  Finally, open the notebook in your Jupyter environment and run through the cells. Happy analyzing!

### Repository Files

* `wine.ipynb`: The main Jupyter Notebook containing all the code and analysis.

* `data/`: This directory contains the `winequality-red.csv` and `winequality-white.csv` datasets.

### License

This project is open-source, so feel free to use it however you like.
