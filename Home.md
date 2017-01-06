# Simple explanations

[algorithms in plain english ](https://rayli.net/blog/data/top-10-data-mining-algorithms-in-plain-english)

[decision trees](https://algobeans.com/2016/07/27/decision-trees-tutorial/)

# Preparing data

[8 Tactics to Combat Imbalanced Classes in Your Machine Learning Dataset](http://machinelearningmastery.com/tactics-to-combat-imbalanced-classes-in-your-machine-learning-dataset/)

[scaling](http://machinelearningmastery.com/rescaling-data-for-machine-learning-in-python-with-scikit-learn/)

# Selecting model

There are a [multitude of issues to consider](https://www.quora.com/What-are-the-advantages-of-different-classification-algorithms) in choosing [the best machine learning algorithm](https://sebastianraschka.com/faq/docs/best-ml-algo.html) for your problem, and it's not always easy to know which model to use — with [model selection](https://sebastianraschka.com/faq/docs/model-selection-in-datascience.html) it's often a good idea to try out simpler methods like Logistic Regression as a benchmark, and then move on to other approaches such as SVM, Decision Trees, and Ensemble methods.

# Model tuning

1) You can also look at the scores of each of the parameter settings with grid_obj.grid_scores_ ...
(or try grid_obj.cv_results_ in sklearn 0.18)

`from IPython.display import display
 display(pd.DataFrame(grid_obj.grid_scores_))`

There you'll see that the grid search is performing a stratified K-Fold cross val with 3 folds as the default. If you want to play with this setting for the grid search, you can set the cv parameter on the grid_obj variable.

2) An interesting idea to experiment with is [visualizing the results of a grid search](http://blog.districtdatalabs.com/visual-diagnostics-for-more-informed-machine-learning-part-3). For example, with SVM tuning you could produce a heatmap of grid scores (below uses [seaborn](http://seaborn.pydata.org//examples/heatmap_annotation.html))...

![grid visualization](https://udacity-github-sync-content.s3.amazonaws.com/_imgs/15447/1465569700/gridscores_heatmap.png)

# Resources

[list of data science resources from the kaggle blog.](http://blog.kaggle.com/2016/09/13/what-were-reading-data-science-resources/)

# Clustering
http://home.deib.polimi.it/matteucc/Clustering/tutorial_html/mixture.html
http://www.nickgillian.com/wiki/pmwiki.php/GRT/GMMClassifier
http://playwidtech.blogspot.hk/2013/02/k-means-clustering-advantages-and.html
http://www.improvedoutcomes.com/docs/WebSiteDocs/Clustering/K-Means_Clustering_Overview.htm
http://stats.stackexchange.com/questions/133656/how-to-understand-the-drawbacks-of-k-means
http://www.r-bloggers.com/k-means-clustering-is-not-a-free-lunch/
http://www.r-bloggers.com/pca-and-k-means-clustering-of-delta-aircraft/
https://shapeofdata.wordpress.com/2013/07/30/k-means/
http://mlg.eng.cam.ac.uk/tutorials/06/cb.pdf
https://www.quora.com/What-is-the-difference-between-K-means-and-the-mixture-model-of-Gaussian



