**Background**  

Analysis of medical images is becoming gradually more automated using sophisticated computer programming and machine learning techniques. For example, machine learning technique have allowed researchers to develop tools that automatically detect possibly malignant lymph nodes on CT images. These methods are extremely useful not only because manual analysis of images is time consuming, but also inter-observer variability in reading scans is often very high. Automated methods and machine learning are able to eliminate this human error as well as utilize a higher sensitivity towards image features. My own research deals with manually finding and placing masks around tumors of positron emission tomography (PET) and computed tomography (CT) images to then feed through an automatic segmentation tool. PET images provide functional information of how metabolically active a volume element (voxel) is, while CT images provide anatomical information. Together, they provide image readers with independent information that help diagnose patients and assess response to therapy.  

While PET/CT images provide us with quantitative information, they are highly dependent on each individual patient. For instance, higher stress levels may cause increased activity in the brain, thus taking away possible uptake in the extremities. This information is taken into account by calculating the background uptake in the liver. Tumor to background ratios are calculated by finding the mean of a 3cm diameter sphere in the lower right lobe of the liver. Thus, although changes in both tumor and liver uptake may occur across timepoints, by normalizing tumor to liver uptake, real changes can be assessed. Placing ROI spheres in the liver is a highly tedious task which needs to be performed individually on every scan.


**Proposal**  

The goal of this project is to develop a tool which automatically places a 3cm diameter sphere in a patient’s liver using both PET and CT scans. There are several steps to this project. First, to locate and segment the liver using PET images, CT images, or a combination of both. Next, we must locate the proper position to place a sphere, which is typically done in the lower right lobe of the liver. Last, we simply generate a voxelized sphere that is 3cm in diameter and place the center of that sphere over the position found previously.

**Possible approaches:**
I have several ideas which may be implemented in each stage of this project.
To find the liver, I can first create an atlas image (Iatlas) of a patient with a pre-segmented liver and pre-placed 3cm diameter sphere in the correct location. Deformable registration of the atlas image to the patient image can be used to locate a potential subregion (Isub) in which the new patient’s liver will be located.
The liver is expected to be rather homogeneous on both the PET and CT images. I can thus calculate the similarity of each voxel with it’s neighboring voxels and perhaps set a threshold to select homogeneous regions only. By doing this on both the PET and CT, I can find where these homogeneous regions intersect and possibly narrow down possible liver regions. If this does not provide satisfactory results, I can combine it with some form of edge detection on both PET and CT to find large volumes inside of which homogeneous PET and CT voxels lie. Segmentation should be rather easy, using either thresholding techniques, some form of edge detection, or gradient based segmentation. The segmented atlas liver will then be registered to the patient liver, allowing the 3cm diameter sphere to be placed in the correct location.

**Timeline of project completion**  

The presentations for this project will take place at the end of April, allowing approximately 3 months for this project to be completed.

_Month 1:_
- Select atlas patient, segment liver, and place 3cm diameter sphere in correct position and prepare test population of about 20 patients (I already have the PET/CT data needed to complete this project through my research in the medical physics department)
- Experiment with deformable registration tools to locate Isub
- Identify thresholds needed to find homogeneous liver regions on PET and CT  

_Month 2_  

- Experiment with liver segmentation tools and edge detection
- Ensure that registration techniques will allow ROI to be placed in proper region
- Make sure technique works on at least one patient – if not, reevaluate methods and come up with new solution  

_Month 3_  

- Finish project and run on entire population. Results will be evaluated by visual analysis
- If I finish early, I plan to apply these techniques to place a 1cm diameter and 2cm height cylinder in the descending aorta. This area is used to measure background uptake in patients with liver disease
- Present final project and submit website