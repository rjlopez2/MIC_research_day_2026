# Segmentation

## Workflow 1 

### Napari+microSAM + fluorescent cells

Steps

1. Launch Napari + microSAM -> Anotator 3D

2. Load picture in the folder:
	
	/storage/homefs/rl18y689/Desktop/dsl_vibe_rs/demo_data/MIC_research_day_2026/images/restauration/CellMigration_WithERK_crop_50f.ome.tiff


3. Load just a channel, channel 1 or two from the same image (previously splitted) from the folder:
	
	/storage/homefs/rl18y689/Desktop/dsl_vibe_rs/demo_data/MIC_research_day_2026/images/restauration/C1-CellMigration_WithERK_crop_50f.ome.tif
	
4. Form the left panel, select:
	1. Image layer: the image with a single channel that you loaded.
	1. Model: "Light Microscopy"
	2. Embedding settings -> select device "cuda"

5. Click on compute embeddings, it takes from few secs to minutes depending the size of the image

6. Click "apply to volume"

7. Click on "Automatic segmentation"


## Workflow 2

### Napari+microSAM + cat picture


Steps

1. Launch Napari + microSAM -> Anotator 2D
2. Load picture in the folder:
	
	/storage/homefs/rl18y689/Desktop/dsl_vibe_rs/demo_data/MIC_research_day_2026/images/restauration/cute_cat.tiff

3. Form the left panel, select:
	1. Image layer: the 2d image
	1. Model: "Natural Images"
	2. Embedding settings -> select device "cuda"

4. Click on compute embeddings, it takes from few secs to minutes depending the size of the image

5. Click on "Automatic segmentation"



## Workflow 3

### Variant1: Fiji/cellpose + cat picture


Steps

1. Launch Fiji

2. Open cute cat image from this location:

	/storage/homefs/rl18y689/Desktop/dsl_vibe_rs/demo_data/MIC_research_day_2026/images/restauration/cute_cat.tiff

3. Open plugin:

	- plugin > BIOP > Cellpose/Omnipose > Cellpose

4. Fill the fields:
	Conda env pat: /opt/conda/envs/cellpose3_env
	Add more parameter: --use_gpu
	specify channels to be used: 
		--chan: 0
		--chan2: -1
5. Wait a few seconds, this may take some time.

6. save mask

7. visualize the mask + image in napari:
	- open napari
	- load cat and mask image
	- convert image to mask
	
	
### Variant2: Fiji/SAM + cat picture

NOTE: Only create ROIs, require additional steps to change ROIs to mask.
1. Launch Fiji

2. Open cute cat image from this location:

	/storage/homefs/rl18y689/Desktop/dsl_vibe_rs/demo_data/MIC_research_day_2026/images/restauration/cute_cat.tiff

3. Open plugin:

	- plugin > SAMJ > SAMJ Annotator

4. on the new windows click "Go"

5. Toggle to "Live" mode

6. Create annotations with the square tool or points

7. See your annotation on the ROI manager to add, remove them




## Workflow 4

### Fiji/cellpose + fluorescent cells image

Steps

1. Launch Fiji

2. Open fluoresce cell image from this location:

	- /storage/homefs/rl18y689/Desktop/dsl_vibe_rs/demo_data/MIC_research_day_2026/images/restauration/CellMigration_WithERK_crop_50f.ome.tiff

3. Adjust LUT color for each channel : 
	
	- (Ctrl + Shift + Z) > select the channel 0 > go to LU and assign green, 
	- same procedure to channel 1 and assign blue

4. Split channel and select the first one using:
	- ctrl + shift + D

5. Open plugin:

	- plugin > BIOP > Cellpose/Omnipose > Cellpose

4. Fill the fields:
	Conda env pat: /opt/conda/envs/cellpose3_env
	Add more parameter: --use_gpu
	specify channels to be used: 
		--chan: 0
		--chan2: -1
5. Wait a few seconds, this may take some time. Monitor in the terminal what is happening

6. Check the mask created (optional -> visualise the mask in napari)




# Restauration

## Workflow 5 

### Cell structures (Actin) + CAREamics

NOTE: multiple GPUs seem to fail. *USE with single GPU*, preferably RTX4090, since it allows more cpu per RAM

Source data can be found [here](https://zenodo.org/records/17736039.)


1. Launch napari-caramics

2. Open plugin:
	plugging > CAREamics > Noise2Void(N2V)

3. Load "big" sample, and the train and val samples, select the plugin "ndbio" to open them 
	- big image: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/actin_structure/big.tif
	- train image: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/actin_structure/train.tif
	- val image: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/actin_structure/val.tif

4. select from the manu:
	- enable 3d
	- type on "axes": zyx
	- epochs: 30
	- batch size: 32
	- patch xy: 16
	- path z: 8

5. Push the "train" button. Wait, this can take few minutes

6. Predict image using the following parameters for fast results:
	- XY tile size: 64
	- Z tile size: 8
	- Batch size: 16

7. Change LUT and adjust scale:
	- reorganise the layers so that the "predicted" image is first and the "big" image is second and run the command:
	- viewer.layers[-1].scale = viewer.layers[-2].scale

8. Visualize and compare the results in 2d and 3d
	


## Workflow 6

### ~~Santa + CAREamics~~

!!! Note
	Replace this workflow by another (see next) using scientific images, since this don't yield to interesting results to show.


1. Launch napari-caramics

2. Open plugin:
	plugging > CAREamics > Noise2Void(N2V)

3. Load big sample, and the train and val samples, select the plugin "ndbio" to open them 
	- Santa: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/santa/santa_in_grindelwald.tif
	- grindelwald_train: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/santa/restauration/grindelwald_train.tif
	- grindelwald_val: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/santa/restauration/grindelwald_tval.tif


4. Select the train and validation images accordingly

5. select from the menu:
	- type on "axes": YXC
	- epochs: 30
	- batch size: 16
	- patch xy: 32

6. click on the configuration wheel and go to the N2V tab:
	- select number of channels = 3
	- use n2v = no
	- Depth unet = 4

7. Push train. Wait, this can take few minutes

8. Predict image using the following parameters for fast results:
	- XY tile size: 64
	- Z tile size: 8
	- Batch size: 16

8. Visualise and compare the results in 2d and 3d


### Giardia? + CAREamics

1. open image with sample to show the target image we want to denoise in Napari. NOTE: Use defaul napari-builtin open tool, no the ndvio plugin:

	- Dextran-476_p1-Crop_small_75f.tif: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/dextran/Dextran-476_p1-Crop_small_75f.tif

2. close the image when finished for the seek of memory saving.

3. open the train and val images:

	- Dextran-476_p1-Crop_train.tif: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/dextran/Dextran-476_p1-Crop_train.tif
	- Dextran-476_p1-Crop_val.tif: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/dextran/Dextran-476_p1-Crop_val.tif

4. We will train one channel at a time. For this presentation only demonstrate channle=0. 

!!! Warning 
	
	Training the multidimentional image in the format of CZTYX is possible for the training step. However, prediciton for some reasosn fails and produce an error. USE only 1 channel at a time isntead. 
	

5. Launch the plugin using Plugins > CAREamics > Noise2Void (N2V)

6. select the images for train and val accordingly in the "**From layers**" tab.

7. Adjust the training parameters accordingly:

	1. Enable 3D = yes
	2. Axes = CZTYX for multiple channels, ZTYX for single channel. For this exercise use single channel configuration.
	3. click on the configuration "wheel" icon and adjust:
		- n2v tab:
			- number of channels = 2
			- use N2V2 model = yes
	4. Epochs = 30
	5. Batch size = 32
	6. Patch size = 32
	7. Patch Z = 16

8. click train to train the model

9. save the model (optional). It seems that saving, closing and reopening the model does not work?

10. use the trained model to predict

	- open the image `SD_m.ome.tif` using the ndevio plugin. IMPORTANT: Opening the tiff format image and de defult napari-builtin pluging toopen the dataset it fails to read properly the axis metadata and the model get confused when predicting.
	
	- adjust the data configuration as described in step 7. Skipping this step will fail in load the model properly.
	
	- in the **Prediction** tab, select:
		- load model from disk: load the model saved `N2V2_3D_careamics_n2v_CH0.ckpt` for CH0.
		- optional: from trained model: ok (Only if you have a trained model loaded in memory)
		- from layer: pick the mCherry channel (CH0)
		- Tile prediction: ok
		- XY tile size: 128 (or reduce to 64 if it complais bc there is not enough memory)
		- Z tile size: 16
		- Batch tile size: 64
	- waif few minutes since this take at least 5 min.

11. rename the predicted image to: `Prediction_CH0`

10. repeat step 10 for channel 1 (optional)

11. visualize the results:
	- change the LUT of the image `Prediction_CH0` to magenta.
	- open the pluging `Layer metadata`and edit the followings field:
		- in the Axes metadata tab:
			- labels: for 0, 1, 2, 3 change to T, Z, Y, X rescetively
			- scale: T=1, Z=0.3, Y=0.065, X=0.065

12. toggle to 3D and align, explore, check the quality of the results.





## Workflow 7

### Cell structures (Actin) + Huygens

NOTE: USE > 2x Instance

1. Launch Huygens

2. Open cell structure image to deconvolve:
	- big image: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/actin_structure/big.tif

3. Start the deconvolution wizard and click "enter wizard"
	- Measure PSF: click ok to defaults (arrow)
	- Preprocessing/cropping: click ok to defaults (arrow)
	- preprocessing/deconvolution algorithm: 
		- Acuity mode: off
	- Estimate parameters/background: click "Auto"
	- accept value
	- deconvolving parameters:
		- Max iter: 30
		- quality threshold: 0.01
	- click deconvolve
	- leave as it is, no autocorrect for bleaching

4. when finished, click all done, accept and save

4. Visualise:
	- select the two images: "big" and "big_decon:0"
	- click on the visualisation tab and then on multirender
	- scroll around to inspect results, check in 2D and 3D and highlight the differences.
	
	
## Workflow 8

### ~~Santa + Huygens~~

NOTE: USE > 2x Instance

1. Launch Huygens

2. Open santa image to deconvolve:
	- Santa: /storage/homefs/rl18y689/Desktop/MIC_research_day_2026/images/restauration/santa/santa_in_grindelwald.tif

3. click on microscope parameters and edit the following metadata values:
	- channel0: R 568 ex. / 590 em.; 
	- channel1: G 488 ex./ 520 em.; 
	- channel2: B 405 ex./420 em.
	- microscope type: Widefield 
	- 0.7 NA
	- Magnification 20x
	- Resolution = 6.5/20= 0.325 um/pixel

4. launch the deconvolution wizard with parameters for each channel:
	- snr = 50
	- Acuity = off
	- Iteration = 30
	- Quality threshold = 0.02

5. start the deconvolution, this takes few seconds

6. save the image:
	- file > save directly > ome.tif format. Accept

7. visualize in huygens or preferable use fiji to check the image:
	- on fiji:
		- open the original image and the deconvoluted one
		- on the deconvoluted one, adjust LUT for each channel: R,G,B
		- Crop a section (mountain peak), to compare the quality of the results.
		- use `ctrl + Z` for managing channels
		- use `t`to add ROI to ROI manager.
		- use `ctr + shift + C`to duplica image or section.



# Visualization

## Workflow 9

### Huygens: "Lung organoids"

Protocol taken from the demo "Advanced 3d Visulaization of Lung Organoid" from Huygens Pro Software. Available at `$HOME/SVI/Protocols/demo.html`on the VIBE desktop.

Goal: 

- Create beautiful 3D representation of a Lung Organoid image sample.

#### Part 1 Visualization

Steps:
- On the right pannel, go to the first tab **"Demos"** and click on open demo image for the "Advanced 3d Visulaization of Lung Organoid" protocol.
- Open the surface rendering:
	- on the top tab, go to Visualization > Visualization 3D > 3D surface.

- Let’s start with visualizing the Nucleus channel. 
	- In the primary segmentation, choose **channel 0**. 
	- Use as segmentation mode **watershed**. 
	- For Visualization, choose color mode: **high contrast**. 
	- For colors, choose colors between red (0) and orange (50).

- Now let’s tune the Overlay to our liking. 
	- In the Overlay tab click on **show the rulers**, and decrease box opacity a bit.

- In the second segmentation group, add **channel 2**. This channel labels the cell membranes. The default color blue is fine

- Now let’s add a Maximum-Intensity Projection (MIP). This is a different type of rendering that does not use segmentation.
	- Under the **MIP tab**, select **channel 1** containing the endothelial cells. The default green color is fine.


#### Part 2 Slicer and simple movie


- Select the slicer tab:
	- click **show**
	- Then z+ and move the slice position all the way to the top. This will be our first scene for our movie.
	- Set the transparency to 0.2 for a better view.

- Select the **Movie** tab:
	- click set view: First Scene.

- Disable the MIP visualization,as is not hidden by the slider.

- In the Slicer tab, move the slicer down. 

- In the Movie tab, choose Set view: Last scene.

- Clik on the movie Icon (button right) to render your video.


