1. 基本步骤：reref--filt 0.1-30hz 50hz--resample--markR
2. 去伪迹：ICA去除眼电心电运动成分--fieldtrip 三标准EEG recordings were carefully checked for any remaining
 artefacts utilising a semiautomatic raw data inspection tool of which
 the maximum allowed gradient voltage step was set at 50 μV/ms, the
 maximal allowed differences of values in intervals was set at 100 μV
 and allowed amplitudes was set at± 100 μV. 
3. 分析：
① EEG：频谱分析（FFT），1s分段--FFT--叠加平均
GFP
② HEP：分段--基线校正--自动去极端值--时频分析