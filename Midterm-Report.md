**The goal of my project is to develop a method to automatically locate the liver using PET and CT scans of patients and place a 3cm diameter sphere in the lower right lobe on the PET image and extract the average value within that sphere. **


While the project goal has not changed, the steps I plan on taking to complete this goal has. Upon further reflection, I realized that approaching this project using registration methods may be a bit backwards. While utilizing a registration tool would be very useful in completing it, I think that having a tool to automatically find the liver would actually be beneficial in performing image registration. As an example of this, my research group has developed tools to perform registration of CT scans “bone-by-bone”, meaning instead of performing deformable registration to warp the entire body, we register each bone individually. This results in a much better registration technique because it factors in how bones move individually but are still rigid volumes. I think it would be even better to go a step further and perform this sort of “organ-by-organ” registration, especially since soft tissue organs like the liver are known to move around quite a bit but still remain in the same shape somewhat. 


So, instead of implementing an atlas patient for registration purposes, I decided to instead “learn” the characteristics of a liver and implement a search algorithm to locate the liver. To do this, I manually segmented the livers in 10 training patients and gathered information about the CT values and PET values within the liver and outside. I also selected 10 patients for a test population. 


Initially, I was hoping to perform a manual search of the entire patient, but I realized that technique was not very robust. To do this, I was relying on the fact that livers are very large and homogeneous on both the PET and CT scans (see Figure 1). I thus wrote a program to generate a large region of interest and step through the image, calculating different features (e.g. maximum, minimum, interquartile range) within the region depending on my results from how livers behaved in the training population. The results were not successful for large populations of patients. I wanted to create something with a little more robustness, so I decided to instead use machine learning techniques to “learn” the characteristics of the liver. 


