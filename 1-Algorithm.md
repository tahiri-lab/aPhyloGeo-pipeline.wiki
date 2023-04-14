![pipeline](https://github.com/tahiri-lab/aPhyloGeo-pipeline/blob/main/images/aPhyloGeo_pipeline.png)

<p align=justify>The aPhyloGeo-pipeline consists of several steps, including ref- erence trees construction, sliding windows, phylogenetic trees construc- tion, preliminary filtering based on the bootstrap threshold, preliminary filtering based on RF distance, phylogenetic trees construction with an ad- vanced method such as RAxML-NG (Kozlov et al., 2019) or FastTree (Price et al., 2009; Liu et al., 2011), further filtering based on the bootstrap threshold, further filtering based on RF distance.

<p align=justify>1. Reference tree construction (Step 1b in Figure): The aPhyloGeo- pipeline takes environmental data on the geographical habitat of the studied species as input. The current version does not accept missing values, so they must be filled in based on professional and statistical knowledge (Afrifa-Yamoah et al., 2020; Popolizio et al., 2021; Sahoo and Dillip, 2022; Başakın et al., 2023). For each environmental factor, a distance matrix is calculated, and then a reference tree is created using the distance matrix and Neighbor-Joining clustering method.

<p align=justify>2. Sliding windows (Step 1a in Figure): The input for the analysis is an alignment of multiple sequences in FASTA format. Both amino acid and nucleic acid sequence alignment data are accepted. The sliding window approach is utilized to extract phylogenetic features from the alignment by scanning it with a window that moves from 5’ (left) to 3’ (right) with a fixed step size. The window size is smaller than or at least equal to the alignment length. The window size and step size are fixed as parameters, and each window is tested for the presence of mutations before proceeding to the next step of the analysis. Only windows with the mutation in at least one locus are allowed to proceed to the next step of the analysis.

<p align=justify>3. Phylogenetic trees construction with minimum-evolution methods (Step 2 in Figure): An evolutionary tree is constructed for each window in which a mutation occurs. We employed the minimum-evolution method, specifically Neighbor-Joining, for the construction of phylogenetic trees. This method is widely used in phylogenetic analysis due to its computational efficiency and accuracy in producing reliable trees from large datasets. The minimum-evolution method, also known as the "least-squares" method, is a distance-based approach to constructing phylogenetic trees (Lachance, 2022). This method involves iteratively joining the closest pairs of organisms based on the pairwise distances between them. The resulting tree is then refined by repeatedly moving the organisms around the tree to minimize the total evolutionary distance, a process commonly referred to as tree "sprucing". The use of the least-squares method has been shown to produce accurate and reliable trees from large datasets, making it a popular choice for phylogenetic analysis (Nei, 1996; Yang and Rannala, 2012). This approach is particularly useful when dealing with large datasets where more computationally expensive methods, such as maximum likelihood, may not be feasible. Overall, the minimum-evolution method is a powerful tool for investigating the evolutionary relationships among sequences and has been widely used in the field of phylogenetics.

<p align=justify>4. Preliminary filtering based on the bootstrap threshold (Step 3 in Figure): The minimum-evolution method is considered simple and robust, but it is less accurate than RAxML-NG (Kozlov et al., 2019) or FastTree method (Price et al., 2009; Liu et al., 2011). The aPhyloGeo-pipeline uses this fast method for the initial filtering of windows to reduce the computational stress when subsequently using complex arithmetic methods. In this step, windows with bootstrap values greater than the threshold are allowed to proceed to the next stage of the analysis.

<p align=justify>5. Preliminary filtering based on RF distance (Step 4 in Figure and Step 5 in Figure): The dissimilarity between each combination of the phylogenetic tree (Step 3 in Figure) and the reference tree (Step 1b in Figure) is calculated using the RF distance. The distance ranges from 0 to 1, with 0 indicating that the two trees are identical and 1 indicating that the two trees have no splits in common (Sul and Williams, 2008). Therefore, windows with RF distance values lower than the threshold are allowed to proceed to the next stage of the analysis.

<p align=justify>6. Phylogenetic trees construction with advanced method (Step 6 in Figure): Recent studies have shown that methods such as RAxML-NG (Kozlov et al., 2019) and FastTree (Price et al., 2009) outperform traditional minimum-evolution methods like Neighbor-Joining (Mihaescu et al., 2009). The RAxML-NG method, an improved version of the popular RAxML method (Stamatakis, 2014), employs a maximum likelihood approach to estimate the evolutionary relationships among organisms using a probabilistic model of sequence evolution. The RAxML-NG method is a multi-threaded method that can efficiently leverage multiple CPU cores, making it faster and more memory-efficient than its predecessor. However, it is computationally demanding and requires high computational power (Hübner, 2021). Therefore, this calculation is performed after preliminary filtering to reduce computational pressure. Alternatively, the FastTree method uses a heuristic approach that combines Neighbor-Joining and maximum likelihood to construct phylogenetic trees. Although not as accurate as RAxML-NG, FastTree is fast, efficient, and can handle large datasets with relatively inaccurate alignments (Liu et al., 2011). Overall, RAxML-NG and FastTree are powerful tools for phylogenetic analysis, with their unique strengths and limitations. Both RAxML-NG and FastTree are available in aPhyloGeo-pipeline. Careful consideration of the dataset and computational resources available can help researchers choose the best method for their analysis.

<p align=justify>7. Further filtering based on the bootstrap threshold (Step 7 in Figure): Windows with bootstrap values greater than the threshold are allowed to proceed to the next analysis stage.

<p align=justify>8. Further filtering based on RF distance (Step 8 and Step 9 in Figure): The RF distance between each combination of the filtered phylogenetic tree (Step 7 in Figure) and the reference tree (Step 1b in Figure) is calculated to identify windows where patterns of genetic variation within species may correlate with geographic features diversity. A window with a low RF distance value suggests a potential correlation between genetic variation and geographic feature diversity. To identify these windows, a threshold is set for the RF distance values. The information for each window with an RF distance below this threshold is recorded. The relevant information was saved in a CSV file.


***

**Reference**

Afrifa-Yamoah,E. et al. (2020) Missing data imputation of high‐resolution temporal climate time series data. Meteorological Applications, 27(1), e1873.

Başakın,E.E. et al. (2023) Developing a novel approach for missing data imputation of solar radiation: A hybrid differential evolution algorithm based eXtreme gradient boosting model. Energy Conversion and Management, (280) 116780.

Hübner,L. et al. (2021) Exploring parallel MPI fault tolerance mechanisms for phylogenetic inference with RAxML-NG. Bioinformatics, 37(22), 4056-4063.

Kozlov,A.M. et al. (2019) RAxML-NG: a fast, scalable and user-friendly tool for maximum likelihood phylogenetic inference. Bioinformatics, 35(21), 4453-4455.

Lachance,M.A. (2022) Phylogenies in yeast species descriptions: In defense of neighbor‐joining. Yeast, 39(10), 513-520.

Liu,K.C. et al. (2011) RAxML and FastTree: comparing two methods for large-scale maximum likelihood phylogeny estimation. PloS one, 6(11), e27731.

Mihaescu,R. et al. (2009) Why neighbor-joining works. Algorithmica, 54, 1-24.

Nei,M. (1996) Phylogenetic analysis in molecular evolutionary genetics. Annual review of genetics, 30(1), 371-403.

Popolizio,M. et al. (2021) Missing data imputation in meteorological datasets with the GAIN method. 2021 IEEE International Workshop on Metrology for Indus- try 4.0 & IoT (MetroInd4. 0&IoT), 556-560.

Price,M.N. et al. (2009) FastTree: computing large minimum evolution trees with profiles instead of a distance matrix. Molecular biology and evolution, 26(7), 1641-1650.

Sahoo,A, and Dillip, K.G. (2022) Imputation of missing precipitation data using KNN, SOM, RF, and FNN. Soft Computing, 26(12), 5919-5936.

Stamatakis,A. (2014) RAxML version 8: a tool for phylogenetic analysis and post- analysis of large phylogenies. Bioinformatics, 30(9), 1312-1313.

Sul,S.J. and Williams,T.L. (2008) An experimental analysis of robinson-foulds distance matrix algorithms. In Algorithms-ESA 2008: 16th Annual European Symposium, Karlsruhe, Germany, September 15-17, 2008. Proceedings 16. Springer Berlin Heidelberg, 2008, 793-804.

Yang,Z. and Bruce,R. (2021) Molecular phylogenetics: principles and practice. Nature reviews genetics, 13(5), 303-314.
