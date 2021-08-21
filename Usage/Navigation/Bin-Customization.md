The System enables users to customize the overview bins. At any granularity, users can merge multiple consecutive bins into a single bin, or split a bin into multiple bins. The other operations include merging all the bins into one single bin and collapsing all the bins into singular bins, i.e., one unique value per bin. Say the user wants to compare summary statistics of Boston and Chicago. In the current organization these two cities are in two different bins. Using the bin customization feature, the user can merge the two bins _Ashville-Boston_ and _Chicago-Denver_ which creates a new bin _Ashville-Denver_. Users can now zoom into this bin and compare summary statistics of the cities in the same view. The interactions for splitting a bin depend on the data type. If the navigation attribute is textual, any bin can be split into as many bins as the number of unique values that bin contains. If the navigation attribute is numeric, users can split the bin into any arbitrary number of bins. 

![](./Images/customize.PNG)
<p align="center"> 
Bin Customization.
</p>

### Performing Bin Customization

_**Step 1:**_ From the menubar select Nav -> Customize Bins.

![](./Images/custS1.PNG)

_**Merge Bins:**_

![](./Images/merge.PNG)

_**Merge All Bins:**_

![](./Images/mergeAll.PNG)

_**Split Bins:**_

![](./Images/split.PNG)

_**Split All Bins:**_

![](./Images/splitAll.PNG)