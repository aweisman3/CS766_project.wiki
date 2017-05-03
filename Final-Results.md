**Locating the Liver**  

As a summary, the location of the liver was found using the workflow shown below.   

![test](https://preview.ibb.co/mniVi5/workflow.png)  

All of the items in bullet points within each box are methods that can (and may need to be) changed to optimize results. However, using only 10 training patients, I was able to have success in locating the liver on all 10 test patients. 

![test](https://preview.ibb.co/kLjaGQ/locations.png)


Note that I found eventually that using both PET and CT features in the machine learning algorithm lead to better results; however, the results using only the CT features were still good (k fold loss of 0.002 vs. 0.004). 


**Segmenting the Liver**


The region algorithm I used generated neighbors in all 3 directions for each point added to the queue and utilized characteristics of both the PET and CT images. The criteria for adding a point to the liver segmentation thus depended on the x-, y-, and z-directional gradients on the CT image, as well as an initial guess of the minimum and maximum values on the PET and CT from a patch around the initial point. There are thus several parameters that need to be tuned: the cutoff for the gradient values, and a cutoff for how much greater/less than the new point is that the initial maximum/minimum of the guess, respectively. The final results from the 3 of the 10 test patients are shown in the figure in the next section. 
Note that while there were some mistakes in the segmentation that need to be fixed (for example the heart is shown segmented in Example 1 of Patient 3), the sphere was still placed in a good spot in all 10 of the patients. 


**Placing the Liver**


Protocols for standardization of PET images call for placement of spheres in the middle, right area of the liver. I thus took used the median voxels in the mask in the y- and z-directions and the 75% quantile in the x-direction and placed the sphere centered at that location. These results are shown in the right column in the figure below. 


![test](https://preview.ibb.co/bUrGO5/Capture.png)
