# Events Content

| Collection | Description |
| - | - |
| [**cmos**](#cmos) | CMOS sensor block |
| [**event**](#event) | event number |
| [**pedestal**](#pedestal) | run number used for pedestal subtraction |
| [**redpix**](#redpix) | Collection of Reduced Pixels (i.e. all pixels passing the selection in modules_config/reco_eventcontent.txt |
| [**run**](#run) | run number |
| [**sc**](#sc) | reconstructed Super-Cluster block |

# Events detail

## <a id='cmos'></a>cmos [<sup>[back to top]</sup>](#content)
| Object property | Type | Description |
| - | - | - |
| **cmos_integral** | Float_t| integral counts of the full CMOS sensor |
| **cmos_mean** | Float_t| average counts of the full CMOS sensor |
| **cmos_rms** | Float_t| RMS of the counts of the full CMOS sensor |

## <a id='event'></a>event [<sup>[back to top]</sup>](#content)
| Object property | Type | Description |
| - | - | - |
| **event** | Int_t| event number |

## <a id='pedestal'></a>pedestal [<sup>[back to top]</sup>](#content)
| Object property | Type | Description |
| - | - | - |
| **pedestal_run** | Int_t| run number used for pedestal subtraction |

## <a id='redpix'></a>redpix [<sup>[back to top]</sup>](#content)
| Object property | Type | Description |
| - | - | - |
| **nRedpix** | UInt_t| nRedpix/i |
| **redpix_ix** | Int_t| x coordinate of the pixel |
| **redpix_iy** | Int_t| y coordinate of the pixel |
| **redpix_iz** | Float_t| number of counts of the pixel (after pedestal subtraction) |

## <a id='run'></a>run [<sup>[back to top]</sup>](#content)
| Object property | Type | Description |
| - | - | - |
| **run** | Int_t| run number |

## <a id='sc'></a>sc [<sup>[back to top]</sup>](#content)
| Object property | Type | Description |
| - | - | - |
| **nSc** | UInt_t| nSc/i |
| **sc_corrintegral** | Float_t| density-corrected integral of the cluster (LEMON-specific calibration) |
| **sc_energy** | Float_t| calibrated energy of the cluster in keV (LEMON-specific calibration) |
| **sc_integral** | Float_t| uncalibrated integral of counts of all the pixels in the cluster |
| **sc_latrms** | Float_t| truncated RMS of the cluster along the minor axis |
| **sc_lchi2** | Float_t| chi-squared of the Gaussian fit to the longitudinal profile |
| **sc_length** | Float_t| length of the major axis of the cluster |
| **sc_lfullrms** | Float_t| full RMS of the cluster along the major axis |
| **sc_lgaussamp** | Float_t| amplitude of the Gaussian longitudinal profile |
| **sc_lgaussmean** | Float_t| mean position of the Gaussian longitudinal profile |
| **sc_lgausssigma** | Float_t| standard deviation of the Gaussian longitudinal profile |
| **sc_longrms** | Float_t| truncated RMS of the cluster along the major axis |
| **sc_lp0amplitude** | Float_t| amplitude of the main peak of the longitudinal cluster profile |
| **sc_lp0fwhm** | Float_t| full width at half-maximum of the main peak of the longitudinal cluster profile |
| **sc_lp0mean** | Float_t| mean position wrt the start of the cluster of the main peak of the longitudinal cluster profile |
| **sc_lp0prominence** | Float_t| prominence of the main peak wrt the local baseline along the longitudinal cluster profile |
| **sc_lstatus** | Float_t| status of the Gaussian fit to the longitudinal profile |
| **sc_nhits** | Float_t| number of pixels of the cluster above zero-suppression threshold |
| **sc_pathlength** | Float_t| curved length of the cluster (made with skeletonization) |
| **sc_pearson** | Float_t| Pearson coefficient of the cluster |
| **sc_redpixIdx** | Float_t(index to Redpix)| index of the first pixel in the reduced pixel (redpix) collection belonging to the cluster |
| **sc_rms** | Float_t| RMS of counts of all the pixels in the cluster |
| **sc_size** | Float_t| number of pixels of the cluster, without zero-suppression |
| **sc_tchi2** | Float_t| chi-squared of the Gaussian fit to the transverse profile |
| **sc_tfullrms** | Float_t| full RMS of the cluster along the minor axis |
| **sc_tgaussamp** | Float_t| amplitude of the Gaussian transverse profile |
| **sc_tgaussmean** | Float_t| mean position of the Gaussian transverse profile |
| **sc_tgausssigma** | Float_t| standard deviation of the Gaussian transverse profile |
| **sc_theta** | Float_t| polar angle inclination of the major-axis of the cluster |
| **sc_tp0fwhm** | Float_t| full width at half-maximum of the main peak of the transverse cluster profile |
| **sc_tstatus** | Float_t| status of the Gaussian fit to the transverse profile |
| **sc_width** | Float_t| length of the minor axis of the cluster |
| **sc_xmax** | Float_t| x position of the rightmost pixel of the cluster |
| **sc_xmean** | Float_t| x position of the cluster energy baricenter |
| **sc_xmin** | Float_t| x position of the leftmost pixel of the cluster |
| **sc_ymax** | Float_t| y position of the topmost pixel of the cluster |
| **sc_ymean** | Float_t| y position of the cluster energy baricenter |
| **sc_ymin** | Float_t| y position of the bottommost pixel of the cluster |

