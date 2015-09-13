# Nonlinear Analysis

On the basis that HR control may contain nonlinear components, there is an increasing interest to study HRV using methods other than the standard linear methods, i.e., time-domain and spectral analysis. These methods are often included under the umbrella term nonlinear HRV analysis. It has been shown that loss of IBI signal complexity [5, 45] and loss of fractal like scaling behaviors [46, 47] may be a general feature of cardiac pathology. Poincaré plot analysis, entropy based measures, and fractal based measures are but a few HRV analysis techniques used.

## Poincaré Plot

The Poincaré plot or first-return map, named after Henry Poincaré, is a plot of IBI intervals versus the previous IBI interval. Poincare plots are a type of nonlinear analysis used to quantify self-similarity [48]. HRV measures based on Poincaré plots are based on the idea that each IBI is influenced by the previous one [49]. Thus, pairs of successive IBI form an attractor in the Poincare’ plot. Often an ellipse is fitted to the plotted data with the long axis along the line of identity defined by . Figure 2.8 illustrates the Poincare’ plot generated using healthy human IBI data. If the center or attractor of the ellipse is located at the mean IBI ( ), then   defines the line perpendicular to the line of identify and passing through the mean [50]. Points above the line of identity indicate a longer IBI than the preceding IBI, and points below the line of identity indicate a shorter IBI than the preceding. Standard deviations along the line of identity (SD2) and perpendicular to the line of identity (SD1) represent the magnitude of the major and minor axes of the ellipse respectively. SD1 represents the SD of the instantaneous beat-to-beat variability or short term variability. SD2 represents the SD of the continuous or long-term variability [48, 51]. In reality the ellipse is primarily a visual aid and the numerical values of the standard deviations SD1 and SD2 contain the important data. Also, the ratio of SD1 to SD2 has been suggested to be strongly associated with mortality in adults with postoperative ischemia [52, 53]. 
 
![](https://raw.githubusercontent.com/wiki/jramshur/HRVAS/images/poincare.png)

Figure 2.8 – Poincare' Plot using healthy human IBI data.

## Sample Entropy

Sample entropy (sampen) is an embedded entropy that attempts to quantify a signal’s complexity or rate of new information generation [54].   To understand how sample entropy is calculated a few definitions follow. Let Xi={x1,…, xi,…xN} represent the original N-long IBI series. Let um+1[i]={xi,xi+1,…,xi+m} and um[i]= {xi,xi+1,…,xi+m-1} represent m+1 and m length vectors/sequences taken from X. Also, let the distance d be the maximum absolute distance between the components of two vectors and is given by  . 

For each i  ≤  N-m a template vector um[i] is compared to all other m length vectors um[j] where i ≠ j and j ≤ N-m. The number of j that satisfy d(u[i],u[j]) ≤ r is set as  . The unconditional probability of randomly selecting two m length sequences from a signal that have a distance less than r using the relative frequency methods is  . Furthermore the averaged probability is given by
	 	
Equation (2.19)



Similarly ,  , and  are calculated for vector lengths of m+1. Finally sample entropy is determined by
	 	
Equation (2.20)



Fundamentally, sample entropy can be described as the negative logarithm of the conditional probability of randomly selecting two m-length sequences, from a signal, that have a distance less than r between them given that they also have a distance less than r if their lengths are increased to m+1. If the sample entropy is zero, then consecutive sequences are identical. Larger values of sample entropy represent higher complexity.

## Detrended Fluctuation Analysis

Fractal scaling or self-similarity are concepts based on the idea that a system or shape can be fragmented into smaller parts where each part resembles one another but on different scales [1]. The Sierpenski triangle is classic example of fractal geiometry. A few examples of fractals occurring in nature include snowflakes, shorelines, crystals, and some ferns. For the case of IBI, the scale is time. Detrended fluctuation analysis (DFA) [55] tries to quantify the fractal like or self-similar properties of non-stationary time series [56, 57]. “This technique is a modification of root-mean-square analysis of random walks applied to non-stationary signals” [58].  The root-mean-square fluctuation of an integrated and detrended time series is measured at different scales and plotted against the size of the scale onto a log-log plot (see Figure 2.9). 
First consider an IBI time series of length N. The IBI series is integrated using 
	 	
Equation (2.21)



where y(k) is the kth value of the integrated series, IBI(i) is the ith interbeat interval, and  is the average interbeat interval for the entire time series. The integrated time series is then separated into segments of length n. A least squares line is fit to the data in each segment to define the local trend denoted by yn(k). Next, the integrated time series is detrended by subtracting the local trend, yn(k) from each segment. Finally, the root-mean-squared fluctuation of the integrated and detrended time series is calculated by
	 	
Equation (2.22)



where m represents the window or scale size. F(m) is computed on a user defined range of time scales. The linear relationship between log(F) and log(n) represents the scaling exponent, α, of the interbeat interval time series. Often two distinct linear regions on the log-log plot are used to describe the short term scaling, α1, and the long term scaling, α2[57]. These two regions are separated by a breakpoint located around 12-16 beats [57]. Figure 2.9 shows the DFA plot for a typical human IBI signal with a break point at 12 beats.
 

![](https://raw.githubusercontent.com/wiki/jramshur/HRVAS/images/DFA.png)

Figure 2.9 – Detrended fluctuation analysis using healthy human data. Short term scaling exponent and long term scaling exponents are represented by α1 and α2. The breakpoint is located at 12 beats.

----

### Page Todo
- finish equations
- finish inline equations
- add cross refs to other pages