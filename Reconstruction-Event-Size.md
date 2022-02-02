**reco_run04152_3D.root (1.034 Mb, 4 events, 264.68 kb/event)**

# Event data
| collection | kind | vars | items/evt | kb/evt | b/item | plot	| % | ascending cumulative % | descending cumulative % |
| - | - | - | - | - | - | - | - | - | - |
| [**redpix**](#redpix 'x coordinate of the pixel') | collection | 4| 92524.00|225.165|2.5| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='171' height='10' />| 86.0%| 86.0%| 100.0% |
| [**sc**](#sc 'number of pixels of the cluster, without zero-suppression') | collection | 38| 335.00|36.278|110.9| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='27' height='10' />| 13.9%| 99.8%| 14.0% |
| [**cmos**](#cmos 'integral counts of the full CMOS sensor') | singleton | 3| 1.00|0.243|249.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.1%| 99.9%| 0.2% |
| [**pedestal**](#pedestal 'run number used for pedestal subtraction') | variable | 1| 1.00|0.083|85.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.0%| 99.9%| 0.1% |
| [**event**](#event 'event number') | variable | 1| 1.00|0.076|78.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.0%| 100.0%| 0.1% |
| [**run**](#run 'run number') | variable | 1| 1.00|0.074|76.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.0%| 100.0%| 0.0% |
**All Events data**| | | | **261.92**| | <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/green-dot.gif' width='98' height='10' />| 99.0%<sup>a</sup> | | |
**Non per-event data or overhead**| | | | 2.76| | <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/red-dot.gif' width='1' height='10' />| 1.0%<sup>a</sup> | | |
**File size**| | | | **264.68**| | | | | |

Note: size percentages of individual event products are relative to the total size of Event data only (or equivalent for non-Events trees).\
Percentages with <sup>a</sup> are instead relative to the full file size.

# Events detail
## <a id='cmos'></a>cmos (1.0 items/evt, 0.243 kb/evt) [<sup>[back to top]</sup>](#event-data)
| branch | kind | b/event | b/item | plot | % |
| - | - | - | - | - | - |
| <b title='integral counts of the full CMOS sensor'>cmos_integral</b> | Float_t | 86.0 | 86.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='69' height='10' />| 34.5% |
| <b title='average counts of the full CMOS sensor'>cmos_mean</b> | Float_t | 82.0 | 82.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='65' height='10' />| 32.9% |
| <b title='RMS of the counts of the full CMOS sensor'>cmos_rms</b> | Float_t | 81.0 | 81.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='65' height='10' />| 32.5% |

## <a id='event'></a>event (1.0 items/evt, 0.076 kb/evt) [<sup>[back to top]</sup>](#event-data)
| branch | kind | b/event | b/item | plot | % |
| - | - | - | - | - | - |
| <b title='event number'>event</b> | Int_t | 78.0 | 78.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='200' height='10' />| 100.0% |

## <a id='pedestal'></a>pedestal (1.0 items/evt, 0.083 kb/evt) [<sup>[back to top]</sup>](#event-data)
| branch | kind | b/event | b/item | plot | % |
| - | - | - | - | - | - |
| <b title='run number used for pedestal subtraction'>pedestal_run</b> | Int_t | 85.0 | 85.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='200' height='10' />| 100.0% |

## <a id='redpix'></a>redpix (92524.0 items/evt, 225.165 kb/evt) [<sup>[back to top]</sup>](#event-data)
| branch | kind | b/event | b/item | plot | % |
| - | - | - | - | - | - |
| <b title='number of counts of the pixel (after pedestal subtraction)'>redpix_iz</b> | Float_t | 183683.5 | 2.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='159' height='10' />| 79.7% |
| <b title='x coordinate of the pixel'>redpix_ix</b> | Int_t | 24946.5 | 0.3| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='21' height='10' />| 10.8% |
| <b title='y coordinate of the pixel'>redpix_iy</b> | Int_t | 21858.5 | 0.2| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='18' height='10' />| 9.5% |
| <b title='nRedpix/i'>nRedpix</b> | UInt_t | 80.0 | 0.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.0% |

## <a id='run'></a>run (1.0 items/evt, 0.074 kb/evt) [<sup>[back to top]</sup>](#event-data)
| branch | kind | b/event | b/item | plot | % |
| - | - | - | - | - | - |
| <b title='run number'>run</b> | Int_t | 76.0 | 76.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='200' height='10' />| 100.0% |

## <a id='sc'></a>sc (335.0 items/evt, 36.278 kb/evt) [<sup>[back to top]</sup>](#event-data)
| branch | kind | b/event | b/item | plot | % |
| - | - | - | - | - | - |
| <b title='chi-squared of the Gaussian fit to the longitudinal profile'>sc_lchi2</b> | Float_t | 1408.8 | 4.2| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.8% |
| <b title='density-corrected integral of the cluster (LEMON-specific calibration)'>sc_corrintegral</b> | Float_t | 1383.8 | 4.1| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.7% |
| <b title='uncalibrated integral of counts of all the pixels in the cluster'>sc_integral</b> | Float_t | 1382.8 | 4.1| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.7% |
| <b title='chi-squared of the Gaussian fit to the transverse profile'>sc_tchi2</b> | Float_t | 1382.5 | 4.1| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.7% |
| <b title='amplitude of the Gaussian transverse profile'>sc_tgaussamp</b> | Float_t | 1366.0 | 4.1| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.7% |
| <b title='amplitude of the Gaussian longitudinal profile'>sc_lgaussamp</b> | Float_t | 1362.2 | 4.1| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.7% |
| <b title='standard deviation of the Gaussian longitudinal profile'>sc_lgausssigma</b> | Float_t | 1359.5 | 4.1| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.7% |
| <b title='mean position of the Gaussian longitudinal profile'>sc_lgaussmean</b> | Float_t | 1356.5 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.7% |
| <b title='mean position of the Gaussian transverse profile'>sc_tgaussmean</b> | Float_t | 1351.8 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='full RMS of the cluster along the major axis'>sc_lfullrms</b> | Float_t | 1342.5 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='standard deviation of the Gaussian transverse profile'>sc_tgausssigma</b> | Float_t | 1341.2 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='x position of the cluster energy baricenter'>sc_xmean</b> | Float_t | 1334.2 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='RMS of counts of all the pixels in the cluster'>sc_rms</b> | Float_t | 1332.2 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='truncated RMS of the cluster along the major axis'>sc_longrms</b> | Float_t | 1326.5 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='y position of the cluster energy baricenter'>sc_ymean</b> | Float_t | 1325.0 | 4.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='full RMS of the cluster along the minor axis'>sc_tfullrms</b> | Float_t | 1322.2 | 3.9| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.6% |
| <b title='truncated RMS of the cluster along the minor axis'>sc_latrms</b> | Float_t | 1316.5 | 3.9| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='7' height='10' />| 3.5% |
| <b title='polar angle inclination of the major-axis of the cluster'>sc_theta</b> | Float_t | 1272.5 | 3.8| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='6' height='10' />| 3.4% |
| <b title='length of the major axis of the cluster'>sc_length</b> | Float_t | 1228.5 | 3.7| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='6' height='10' />| 3.3% |
| <b title='length of the minor axis of the cluster'>sc_width</b> | Float_t | 1224.5 | 3.7| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='6' height='10' />| 3.3% |
| <b title='full width at half-maximum of the main peak of the transverse cluster profile'>sc_tp0fwhm</b> | Float_t | 1009.0 | 3.0| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='5' height='10' />| 2.7% |
| <b title='prominence of the main peak wrt the local baseline along the longitudinal cluster profile'>sc_lp0prominence</b> | Float_t | 943.8 | 2.8| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='5' height='10' />| 2.5% |
| <b title='amplitude of the main peak of the longitudinal cluster profile'>sc_lp0amplitude</b> | Float_t | 933.2 | 2.8| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='5' height='10' />| 2.5% |
| <b title='full width at half-maximum of the main peak of the longitudinal cluster profile'>sc_lp0fwhm</b> | Float_t | 915.8 | 2.7| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='4' height='10' />| 2.5% |
| <b title='x position of the rightmost pixel of the cluster'>sc_xmax</b> | Float_t | 895.0 | 2.7| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='4' height='10' />| 2.4% |
| <b title='y position of the topmost pixel of the cluster'>sc_ymax</b> | Float_t | 869.8 | 2.6| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='4' height='10' />| 2.3% |
| <b title='x position of the leftmost pixel of the cluster'>sc_xmin</b> | Float_t | 823.2 | 2.5| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='4' height='10' />| 2.2% |
| <b title='y position of the bottommost pixel of the cluster'>sc_ymin</b> | Float_t | 813.8 | 2.4| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='4' height='10' />| 2.2% |
| <b title='number of pixels of the cluster above zero-suppression threshold'>sc_nhits</b> | Float_t | 757.8 | 2.3| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='4' height='10' />| 2.0% |
| <b title='number of pixels of the cluster, without zero-suppression'>sc_size</b> | Float_t | 607.0 | 1.8| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='3' height='10' />| 1.6% |
| <b title='index of the first pixel in the reduced pixel (redpix) collection belonging to the cluster'>sc_redpixIdx</b> | Float_t(index to Redpix) | 573.8 | 1.7| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='3' height='10' />| 1.5% |
| <b title='mean position wrt the start of the cluster of the main peak of the longitudinal cluster profile'>sc_lp0mean</b> | Float_t | 539.2 | 1.6| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='2' height='10' />| 1.5% |
| <b title='status of the Gaussian fit to the longitudinal profile'>sc_lstatus</b> | Float_t | 154.5 | 0.5| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.4% |
| <b title='status of the Gaussian fit to the transverse profile'>sc_tstatus</b> | Float_t | 144.2 | 0.4| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.4% |
| <b title='curved length of the cluster (made with skeletonization)'>sc_pathlength</b> | Float_t | 126.8 | 0.4| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.3% |
| <b title='Pearson coefficient of the cluster'>sc_pearson</b> | Float_t | 123.5 | 0.4| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.3% |
| <b title='calibrated energy of the cluster in keV (LEMON-specific calibration)'>sc_energy</b> | Float_t | 122.8 | 0.4| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.3% |
| <b title='nSc/i'>nSc</b> | UInt_t | 76.0 | 0.2| <img src='http://gpetrucc.web.cern.ch/gpetrucc/micro/blue-dot.gif' width='0' height='10' />| 0.2% |

