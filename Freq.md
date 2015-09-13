##  Frequency-Domain Analysis

Fluctuations in HR are often thought to be periodic and occurring on many time scales [20]. Quantifying these fluctuations within the IBI time series can be done by calculating the power spectrum density (PSD). The PSD presents spectral power density of a time series as a function of frequency. Therefore, PSD estimates can give information about the amount of power in which certain frequencies contribute to a time series. 

In general, frequency-domain HRV analysis is concerned with four previously mentioned frequency oscillations or bands [4]: ULF, VLF, LF, and  HF. For humans ULF, VLF, LF, and HF frequency bands are defined to be 0-0.0033 Hz, 0.003-0.04 Hz, 0.04-0.15 Hz, and 0.15-0.4 Hz respectively. The ULF and VLF are often ignored due to the lack of long data recordings needed to accurately resolve these frequencies or due to the use of IBI detrending techniques that may destroy information within those bands. 

Typical HRV measures taken from frequency-domain analysis are powers within frequency bands and ratios of powers. The amount of power contained within a frequency band is obtained by integrating the PSD between the band frequency limits. Measures of spectral power are reported as absolute (aVLF, aLF, aHF), percentage of the sum of aLF and aHF (pLF, pHF), or normalized to total power (nLF, nHF). In addition to the power measures, the ratio of LF to HF (LFHF) provides a so called sympatho-vagal balance. Finally, less commonly mentioned measures are the peak frequencies within the VLF, LF, and HF bands.

Estimating the PSD can be performed using many methods, but methods based on Fast-Fourier Transform (FFT) and autoregressive (AR) modeling are perhaps the most popular in spectral analysis of HRV [20]. Classical power spectrum estimates developed by Bartlett (1948), Blackman and Tukey (1958), and Welch (1967) are examples of methods based on FFT [21]. Because the FFT makes no assumptions on how the data are generated the classical methods are often referred to as non-parametric. The AR power spectrum methods do make assumptions and are therefore called parametric. Contributing to the popularity of the FFT based estimates are their simplicity, broad understanding, and ease of computation using modern computers and software. 

However, both FFT and AR based PSD estimates have prerequisites that are seldom if ever met by biological signals such as cardiac IBI series [22]. Both methods require the analyzed time signal to be stationary and evenly sampled, which is inherently not the case with IBI signals [7, 21]. The commonly used linear and cubic spline resampling were shown to overestimate the LFHF ratio with an error that is greater than the error between population differences [23]. Consequently, other methods such as the Lomb-Scargle periodogram and methods based on wavelet transforms are becoming popular [24-29]. Lomb-Scargle does not require resampling and wavelet transform based estimates do not require stationarity [30]. Despite the aforementioned limitations of FFT and AR based PSD estimates, they are widely used in HRV.

## Welch Periodogram
To understand Welch’s periodogram one must first understand the discrete Fourier transform (DFT), the basic periodogram, and the modified periodogram. The N-point DFT of a random variable X(n) is given by
	 	

Equation (2.10)



Practical computations of the DFT use the FFT for speed advantages. The periodogram, extension of the DFT, is a basic method of estimating power spectral density of a time series and is given by
	 	

Equation (2.11)



Reducing spectral leakage of the periodogram can be accomplished by incorporating a weighted windowing function w(n), e.g. Hamming and Hanning, to the input series. Data near the edges of the time series are given less weight compared to data nearer the center. Thus, the modified periodogram is given by
	 	
Equation(2.12)



where  . Finally, in an effort to reduce the variance of the periodogram estimation, the Welch method separates the data series into N overlapping segments.  As with the modified periodogram the Welch method applies a weighting window to reduce spectral leakage, but weighting is applied to each segment. Finally an averaged PSD is calculated using all segments. Power spectral density by the Welch periodogram is given by
	 	
Equation (2.13)

where   is the ith modified periodogram from the data series.

## Burg Periodogram

Autoregressive spectral estimation methods differ from non-parametric methods in that they attempt to model the data instead of estimating the PSD directly. Several modeling methods exist for AR spectrum estimation, but the Burg method is the most common in HRV [2, 31, 32]. 

The power spectrum of a pth order autoregressive process is given by
	 	
Equation (2.14)



where εp is the total  least square error, fs is the sample rate, and  are the Burg AR model parameters [33]. Boardman, et al. suggests that a model order of p=16-20 is a sound choice for HRV in human IBI resampled at 2-4 Hz [34].

# Lomb-Scargle Periodogram

As mentioned before the Lomb-Scargle periodogram (LSP) method of estimating PSD does not require resampling. The LSP only uses available data. Conceptually LSP estimates the frequency spectrum by performing a least squares fit of sinusoids to the data. Unlike Welch’s periodogram weighted windowing functions are not applied to data in LSP because standard weighting methods cannot be applied to unevenly sampled data. The LSP of a non-uniformly sampled, real-valued data sequence X of length N for arbitrary times tn is defined by
	 	
Equation (2.15)



where   and σ2 are the mean and variance of the time series, and  .  τ is a frequency dependent time delay, defined to make the periodogram insensitive to time shift[24-26]. A more detailed description of the LSP appears in [25, 35].  Clifford, et al. showed that ectopic beat removal of up to 20% of the data points in an IBI signal does not introduce a “significant” error in frequency-domain HRV measures based on LSP [23]. Because of the resistance to errors from data removal and resampling, LSP could be the preferred power spectrum estimation method for HRV. Comparison of the Welch, Burg, and Lomb-Scargle (LS) periodograms are presented in Figure 2.4. 

![](https://raw.githubusercontent.com/wiki/jramshur/HRVAS/images/3-freq_2.png)

Figure 2.4 – Comparison of PSD estimates. Estimates include (a) Welch periodogram, (b) Burg autoregressive periodogram, and (c) Lomb-Scargle periodogram estimates. HRV frequency bands are labeled as very low frequency (VLF, 0-0.04 Hz),  low frequency (LF, 0.04-0.15 Hz), and high frequency (HF, 0.15-0.4 Hz). PSD’s computed using preprocessed IBI from healthy human. Powers represent percent of total power.

----

### Page Todo
- clean up equations
- Add cross refs to other pages