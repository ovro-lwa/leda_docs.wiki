<pre>

Input file keys are (the following list is under construction):
Required parameters
	 ObservationFrequencyBase=flt     : REQUIRED. Lower edge of the frequency band (MHz)
	 ObservationTimeBase=flt          : REQUIRED. Lower edge of the observing interval (MJD)*
	 ObservationLSTBase=flt           : REQUIRED. Lower edge of the observing interval (LST hours)*
RTC parameters
	 BaseFilename=str                 : REQUIRED in UVFITS input mode.
	 ReadAllFromSingleFile=bool       
	 SingleFileAcrossNodes=bool       
	 BaseTimestep=int                 : in multi-file mode, start at this time id [0]
	 CUDADeviceID=int                 : CUDA device number [0]
	 NumberOfDevices=int              : Number of CUDA devices [1]
	 UseThreadedVI=bool               : Use buffered input [1]
	 UsePacketInput=bool              : Use packetized interface [1]
	 UseCorrelatorInput=bool          : Receive packets from the correlator [0]
	 CorrelatorPort=int               : Socket port for packets [65535]
	 SetTimeDecorrelationLimit=flt    : Set the threshold value to set time decorrelation limit
	 ImageInfoPort=int                : not currently used
	 MasterIP4Address                 
Array parameters
	 ArrayNumberOfStations=int        : Number of antenna tiles*
	 ArrayName=str                    
	 ArrayFile=str                    
	 ArrayIs32T=bool                  : [0]
	 ArrayIsLWA1=bool                 
	 ArrayPositionLat=flt             : [deg]
	 ArrayPositionLong=flt            : [deg]
Observing parameters
	 ObsType=int                      : not currently used
	 NumberOfIterations=int           
	 ChannelBandwidth=flt             
	 NumberOfChannels=int             
	 CorrDumpTime=flt                 
	 CorrDumpsPerCadence=int          
	 NumberOfIntegrationBins=int      
	 MaxFrequency=flt                 
	 VisScale=flt                     
	 useFastPrimaryBeamModels=bool    
	 useStoredCalibrationFiles=bool   
	 doMWArxCorrections=bool          
	 doRFIflagging=bool               
	 ObservationPointCentreHA=flt     : Approx. tile pointing [hrs] use dipole delays if possible
	 ObservationPointCentreDec=flt    : Approx. tile pointing [deg] use dipole delays if possible
Calibration parameters
	 DoCalibration=bool               
	 SourceCatalogueFile=str          
	 NumberOfCalibrators=int          
	 NumberOfIonoCalibrators=int      : not currently used (set to N_CAL)
	 NumberOfSourcesToPeel=int        
	 NumberOfSourcesToPrePeel=int     
	 CMLUpdateRateMax=flt             : not currently used (set to 0.33)
	 doRawDataCorrections=bool        
	 applyDIcalibration=bool          
	 generateDIjones=bool             
	 FitRubberSheets=bool             : not currently used
	 FitPrimaryBeams=bool             : not currently used
	 StoreCalibrationData=bool        
Imaging parameters
	 MakeImage=bool                   
	 ObservationImageCentreRA=flt     : [hrs] defaults to pointing center
	 ObservationImageCentreDec=flt    : [deg] defaults to pointing center
	 FieldOfViewDegrees=flt           
	 FscrunchChan=int                 
	 ApplyPixelWeights=bool           
	 StorePixelMatrices=bool          : Currently only working in CPU-only mode and when GridDataWithMethod = 0 or 1.
	 GridDataWithMethod=int           : 0 (Anti Aliasing), 1 (img-dom AA), 2 (AA*conj(gain)), 3 (conj(gain))
	 DoRegriddingWithProjection=int   : HEALPIX NSIDE (0: no re-gridding, 1: freq. dep. defaults)
	 RegridMethod=int                 : 0 (curved sky), 1 (flat sky), 2 (weighted average interp.)
	 MakeStokesSnapshots=bool         
	 MakeWeightedSnapshots=bool       
	 WrapProjection=?                 
	 UseSharedMemoryOutput=bool       
	 IntegrateImages=bool             
	 calBaselineMin=flt               minimum baseline length to include during calibration. Default is 0 wavelengths.
	 calBaselineMax=flt               maximum baseline length to include during calibration. Default is no maximum.
	 calShortBaselineTaper=flt        sigma of a Gaussian taper for short baselines during calibration. Defaults is 20 wavelengths
	 calLongBaselineTaper=flt         sigma of a Gaussian taper for long baselines during calibration. Default is no taper.
	 calUniformWeighting=bool         : not currently used
	 calRobustWeighting=bool          : not currently used
	 calRobustnessParameter=flt       : not currently used
	 ionoBaselineMin=flt              : not currently used
	 ionoBaselineMax=flt              : not currently used
	 ionoShortBaselineTaper=flt       : not currently used
	 ionoLongBaselineTaper=flt        : not currently used
	 ionoUniformWeighting=bool        : not currently used
	 ionoRobustWeighting=bool         : not currently used
	 ionoRobustnessParameter=flt      : not currently used
	 imgBaselineMin=flt               
	 imgBaselineMax=flt               
	 imgShortBaselineTaper=flt        
	 imgLongBaselineTaper=flt         
	 imgUniformWeighting=bool         : currently box size = 1 uv bin
	 imgRobustWeighting=bool          : not currently used
	 imgRobustnesParameter=flt        : not currently used
	 DoUVsamplingAccum=bool           : SPECIAL MODE! Skips imaging.
	 UseAccumUVsampling=bool          : SPECIAL MODE!
	 ReadMetafitsFile=bool            : reads metadata from the metafits file
	 MetafitsFilename=str             : basename of the metafits file
Other parameters
	 SimulatorMode=bool               
	 SimCatalogueFile=str             
	 NumberOfSimSources=int           
	 BeamParametersFile=str           
	 atomicMAPSvis=bool               
	 LogFilePath=str                  
	 GetTiles=?                       
	 writeVisToUVFITS=bool            
New parameters

*: when reading from uvfits files, these entries are determined from header information

</pre>