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
	- conver image to mask
	
	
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
	Replace this by another using scientific images,since this don't yield to interesting results to show.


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


### Vesicles + CAREamics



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

### Santa + Huygens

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



