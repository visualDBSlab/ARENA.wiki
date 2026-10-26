The difference between LOO and LOOCV.
And how to build up a project to predict the outcome of DBS therapy.

***


Let’s start from the beginning with a purely fictional case.

# Research question

Imagine, you came across the neuromorality network: a brain network that controls for altruistic of psychopathological behaviour.

The amygdala is one of the involved structures, and you have access to 100 patients that are implanted in the amygdala area. You wonder if the data can be used to do something cool.

You decide to make a predictive model for the amygdala-area in order to find stimulation settings to make your patients show more altruistic behaviour. 

You define the research question as follows:
> Is the stimulation within the amygdala area effecting moral behaviour? And if so, can the VTA location be used to reliably predict the moral behaviour?

A subquestion would be:
> What is the role of the neuromorality network?

# Clinical values
In order to measure moral behaviour you search for clinical values to train your model on. You discover it is hard to capture moral behaviour with a single quantifiable number. The occurrence of criminal offenses, for example, is too low in your sample size of 100. This would inevitably result in an underpowered statistical analysis.

Also, you found that self reporting on morality is unreliable. 

Therefore you search for variables that are not binary (yes, no), but will have some value for all subjects in your cohort, and are reliable.

You ask yourself the question, when do we need the morality network? Which choices that weigh personal pleasure against inflicting pain and suffering do we make each day?

 And you decide to use the following clinical values:

> Clinical values
> 1. kg of yearly meat consumption compared to the baseline. (Slow response, can only be estimated after several months via a well designed questionnaire)
> 2. Emotional response to slaughterhouse footage (Based on heartrate, can be measured acutely, but might be influenced by stress, coffee, sleep)

To test if the acute score is a good proxy you run a calculation. It shows that a higher meat consumption is significantly correlated with a lower emotional response to the footage (R2 = 0.4, p<0.05). The level of stress induced by watching the footage is not similar to the activation of the neuromorality network, because it doesn’t involve decision making. 

Although the correlation is significant, you conclude for now that the acute score is not sufficient because the R2 is too low.


# Network
Based on a functional MRI analysis that your colleague has run, the ventromedial Prefrontal cortex (vmPFC) activity seems to correlate with baseline of meat consumption. A region of interest (ROI) was determined, and your friendly colleague has already defined a connectivity score between the VTA in the amygdala area and the ROI by comparing the time signals in these areas in a functional connectome. Synchronous time signals suggest a functional connectivity between these two areas. Perhaps the modulation of this network influences if pleasure if preferred over peace.

The connectivity analysis was done on an averaged out model brain. Whether the VTA area is truly functionally connected to the ROI remains unknown. This could be done, but it would involve rescanning all 100 patients.

You write the connectivity value down as your third value associated to the VTAs.

> Clinical value
> 3. Connectivity to the generic neuromorality network

You decide to run a straightforward correlation between the connectivity to the network (value 3) against the yearly meat consumption (value 1).  Which effect do you expect to find? Is it a positive correlation or a negative correlation?

# Summary so far
So far you have collected 100 patients, preprocessed in either Suretune, brainlab or lead-dbs. And each patient is associated with 3 values: meat consumption, heart rate and connectivity to the vmPFC, a proxy for the neuromorality network. 

Let’s first make a predictive model for the behaviour, then make a model for network, then see how these models align. 

Making a model starts with making a heatmap, afterwards we train and validate the model.

# Heatmap
A heatmap is just a cube, made up of many tiny cubes, called voxels. Each voxel has a value, which is the result of a statistical test which is performed for each voxel. More details on that test will follow.

A VTA covers a small volume of the heatmap. And for that volume we know exactly the effect of stimulation in one patient. The idea is to use many patients to know what happens in a larger region. But each patient is unique so they respond differently: the observed effect might be influenced by other factors too such as the season, and the location of the VTA might be a little bit wrong. Therefore we need statistics to say something about the probabilities.

Let’s first normalize the data. Although it is not mandatory for the statistics to work, in this case it is helpful because the three values have very different units.

## Z-transform
Let’s assume the following, in the cohort the yearly meat consumption compared to baseline ranges from -40kg to +60kg. On average it is +5,5kg. Let’s assume it is normally distributed.

First we’re going to center the data around 0. And then scale it so that it has the same width. So we take each datapoint, and subtract the mean, this way the mean of the normalized data will become 0. Then we divide it by the standard deviation, this way the standard deviation of the normalized cohort will become 1. After normalization an average change of meat intake will have a value of 0. Extremely low or high differences in intake will typically be within -3 or +3. 

## Statistical test
Although a lot of different tests can be executed, in this example we’re going to only use the two-sample t-test. Each voxel runs a test, so let’s look at one voxel.

First we find all the VTAs that are present in that location. Let’s say you find 20 out of 100. We ask the question: is this group of 20 VTAs different compared to the remaining 80? Or more specifically, is the average of this subset higher than the average of the remaining VTAs? The two-sample t-test returns an internal value (t-statistic), and a universally used p-value. The combination of the two numbers gives something which has shown to be very useful: the signed-p-value.

A low p value indicates that the probability is low that a difference this large is possible with data with equal means. Simply put: a low p-value means you are onto something fun because it suggests there is a difference between the subsets. We’re going to flip it, so that higher values equal more fun. Whether the subset is above or below average is indicated by the sign of the t-test. We multiply the flipped p-value with the sign, so that a positive number refers to a higher average, and a lower number refers to a lower average.

To summarize, each voxel gets a value ranging from -1 to +1. Where boring cases gravitate towards 0, and voxels that show a remarkably different average are close to -1 or +1. The only thing left before saving the heatmap is smoothing.

## Smoothing
Smoothing is a way to ease out the wrinkles, and we should not hold back on doing this. A VTA is a blunt object. It’s diameter is easily greater than 10 voxels. (A voxel is a cube with sides of 0.25mm). We’re not intending to draw a painting where the details are smaller than the point of our pencil. In fact, a good drawing shows its likeliness if you look though your eyelashes. Details only matter if the overall shape is correct.

Because our VTAs are binary – you are either inside or outside the shape – it creates edge effects. Also known as high frequency noise. And noise is not our friend. Smoothing  gets rid of the noise by applying a low pass filter, or averaging out between the neighbours of a voxel.

A smoothed heatmap is prettier, and easier to interpret. It’s also critical to train a robust prediction model.

It is important to realize that usually running a statistical test many times, will result in false positives. Since the default heatmap in ARENA consists of over 8 million voxels, the p value is meaningless. The Family Wise Error Rate of repeating a test this often results in 1. That means that it is inevitable that at least one false positive voxel appears in the heatmap.

However, think of it this way: our interest is not to make radical conclusions from one single voxel. The loss of meaning of one single p-value is a sacrifice we are willing to make to allow for a higher resolution. Again, the solution for this is smoothing. Larger and stronger patterns will survive.


# Prediction Model
Great! We have mapped out areas that are statistically more often related to a difference in meat intake after stimulation. Intuitively, we can place a VTA in positive area, and expect an increase in meat consumption. But what is the math that supports this decision?

We’re going to cover the sampling method, and then understand the concept of linear regression before we go on to train a model in a leave-one-out fashion.

## Sampling Method
Imagine you place a VTA somewhere in the heatmap. How should it read the map, knowing that a VTA could consist of hundreds of voxels? The simplest shortcut is to take the average value. But this reduces all the nuance of the heatmap to just one number. Ideally, we want to have a standardized way to know how many low, mid, or high values it sees. 

Therefore the most used sampling method, by our group, sorts all values in 15 bins. The 8th bin, the one in the middle, counts all values that are approximately 0. The 1st bin counts the number of values that are roughly -1. We call this the 15-bins histogram approach. 

We take 15 bins because it works. Choosing too few bins oversimplifies the heatmap. Choosing too many bins gives too much freedom to the training algorithm, making it prone to overfitting. We consider it a good habit to not change the number of bins for every project as a way to limit p-hacking (The urge to torture your data long enough until the results are just significant). 

This is how it works. If a VTA is presented with a heatmap, it will produce 15 numbers. They are called predictors, and they are often written down as X¬1 until X¬15, we will also add X0. 

## Linear model
A linear model is fundamentally just a simple straight line. Y = b*x. The slope, ‘b’, is the only variable. And finding the best value for ‘b’ is what we call training a model.   

In our case we have more X-values: 16. 15 are based on the histogram, and the other one (X0) is always 1.

They are simply added up:

Y =      b0 *  X0        +         b1*  X1       +  … +    b15*  X15


Training means: finding the best values for all the b’s. In a perfect world you would put your VTA inside a heatmap. Sample all the values that it finds. Condense that into 15 numbers. Multiply those with their own b value. Add it all up, and the answer is exactly the clinical value.

In reality there is always an error. A clever mathematical method, linear regression, is able to reliable find the set of b-values that reduces the error across all VTAs to a minimum.

## LOO training
So far we had 100 patients and we made 1 heatmap. If we’re going to sample these same patients in the heatmap to get our X-values, we’re running into trouble.

Is it fair to sample a heatmap with a VTA which was already used when making the heatmap? No, not really. If your cohort was huge, the effect would be hardly noticeable, but especially at the far ends where only a few VTAs end up, the impact would be large.

So instead of building the heatmap with 100 patients, we’re going to use 99 patients, so we have one left for sampling it.

In fact, after we did this, we’re going to repeat this trick 100 times. So we make 100 unique heatmaps, based on 99 patients. So that we can get 100 clean sets of X values.

Imagine filling up every cell of this table.

   | Y | X0 | X1 | X2 | X.. | X14 | X15
 1 |   |  1 |    |    |     |     |    |    
 2 |   |  1 |    |    |     |     |    |    
 3 |   |  1 |    |    |     |     |    |    
 ..|   |  1 |    |    |     |     |    |    
99 |   |  1 |    |    |     |     |    |
100|   |  1 |    |    |     |     |    |    


This table is the input for the training. In other words: finding the best combination of ‘b’ values to minimize the error.

Clinical value = X·b + ε.

Are we there yet? Almost. 
We have found a useful clinical value, normalized the data, trained a model by making 100 heatmaps sample them, and fitting a line through all the datapoints by finding the b-values to approximate the true clinical value

But how reliable is this line? Can we use it to really predict a new case? We need a validation.


# Validate the model
Validating a model is a tricky thing. It can mean a lot of different things. How do you actually know if a model works? The harshest critic will say that you only know by testing it on data acquired at a different site, processed by different people. 

What other options do we have?
Experimenting on humans takes a lot of preparation and experimenting on animals is not okay because it is perhaps not fair to skip informed consent because they are of a different species to which we feel superior. 

So, we have to find a smarter solution to validate differently. There are several options. 

One option is to cross validate this model on our different clinical value. We have proven that the acute heart rate response is somewhat correlated to the dietary choices possibly because they are controlled by the same network. But the connection was weak.

Seeing if the predicted values match up with the heart rate, by running a correlation is easy to test. However, failure to demonstrate a correlation does not invalidate the model.

The best option we have is to test it on exactly what is was built for. Luckily there is a way to apply it on the same data.


## Leave one out crossvalidation
Imagine you had no computer, and calculations would be expensive. You might consider building your model with 80 patients, and test it on the remaining 20. This would be a fair validation. Since today computation power is cheap, we can increase the number of patients inside the model to 99. Test the model on the remaining patient. And repeat this 100 times.

“Wait”, you might think, “didn’t we just do this?” 

No. Previously we made 100 unique heatmaps, which resulted in 100 clean sets of X-values. We’re not going to revisit this. The 100 clean sets of X-values are now our input.

This time, we’re also going to make 100 prediction models. With 100 different sets of b-values. Each model will predict the left-out patient. 

In the end we will have 100 predictions, based on 100 models of 99 patients. 

A correlation between the 100 predictions and the 100 true clinical values will be a convincing statistic for publication.

To summarize:
The LOO resulted in:
* 100 patients
* 100 heatmaps
* 100 clean X-scores
* 1 trained model

The LOOCV goes one step further:
* 100 patients
* 100 heatmaps
* 100 clean X-scores
* 100 trained models
* 100 independent predictions
* 1 correlation of the predictions against the truth

# Network analysis
Besides the clinical value, we also have the connectivity value to the vmPFC. This might teach us more about how this connects to the neuromorality network. 

Therefore we swap the meat consumption stats for the connectivity values. But run the same analysis.

There are a couple of interesting things we could do here.

Firstly, already for each voxel in the heatmap we can calculate the functional connectivity to the vmPFC. This results in a sort of heatmap by itself. 

But since we have an averaged out connectivity value for our relatively large VTAs. It is interesting to see if the heatmap at this VTA level corresponds to the voxel-specific-connectivity heatmap. 

Are they similar? what information is lost?

## Compare network analysis with prediction model
Finally, you compare the connectivity heatmaps (the VTA-based map and the voxel-based map) with the meat consumption map. A spatial correlation will quantify the similarity. A spatial correlation is just a normal correlation if you would convert the 3D block of data to one long list of voxel values.

Visualizing the significant regions in relation to anatomical atlas structures finally helps to put the puzzle pieces together. You can now see which regions are really significantly related to the network, and which regions, when they are part of a VTA, are strongly associated to changing the moral decision making. 



