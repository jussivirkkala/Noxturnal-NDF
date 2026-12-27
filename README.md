# Noxturnal
 
Utilities (Matlab) for accessing Noxmedical, Noxturnal  https://noxmedical.com/products/noxturnal-software/ data files .ndf.  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND... (MIT license)

# .nif
See [nox-nif-decoder](https://github.com/SBerda/nox-nif-decoder) repository.

# .ndb
Event files are SQLite format. You can use e.g. https://sqlitebrowser.org/ to read files.

# .ndf
Matlab reading and writing [ndf.m](ndf.m). Incomplete reverse engineering of file format. You can download demonstration recordings from https://support.noxmedical.com/hc/en-us/sections/201822583-PG-Demonstration-Recordings.

```
1) Reading ndf

nox=ndf('')               % dialog
nox=ndf('Pressure.ndf')   % load data
datestr(nox.start,'yyyy-mm-dd HH:MM:SS.FFF')

2) Writing ndf. Provide complete ascii .header or needed fields

nox.Type='Sine100Hz-100uv'; 
nox.Unit='V'          % default
nox.Label=nox.Type;   % default   
nox.Format='Int16'    % default
nox.Offset=0;         % default
nox.start=floor(now()*24*60*2)/(24*60*2);
nox.Scale=1e-6;
nox.SamplingRate=100;
t=1/nox.SamplingRate:1/nox.SamplingRate:90;
d=[];                 % 1-100 Hz, 100 uV
for f=1:1:100,        
  d=[d sin(2*pi.*t*f)*100e-6];
end
nox.data=d;           % create ndf file
ndf('Sine100Hz-100uV.ndf',nox);  
```

### Comparing ECG and SpO2 timestamps

Use trusted recordings and substitute the channel filenames from the same study.
The default `datestr` display hides milliseconds. For each nonempty channel,
`t{k}(i)` is the serial date number for sample `data{k}(i)` in block `k`.

```matlab
ecg = ndf('ECG.ndf');
spo2 = ndf('SpO2.ndf');
fmt = 'yyyy-mm-dd HH:MM:SS.FFF';
datestr(ecg.t{1}(1), fmt)
datestr(spo2.t{1}(1), fmt)

% Positive means the first stored SpO2 sample is later.
deltaMs = round((spo2.t{1}(1) - ecg.t{1}(1)) * 86400000)
```

To measure each channel against the study clock, use the same reference for
both. Replace the example date and time with the known study start.

```matlab
studyStart = datenum(2025, 1, 1, 19, 0, 0);
ecgStartMs = round((ecg.t{1}(1) - studyStart) * 86400000)
spo2StartMs = round((spo2.t{1}(1) - studyStart) * 86400000)
ecgSeconds = cellfun(@(t) (t - studyStart) * 86400, ecg.t, 'UniformOutput', false);
```

For example, if the first ECG sample is at 19:00:00.350, `ecgStartMs` is 350.
Use `ecgSeconds{k}` with `ecg.data{k}` to preserve gaps between blocks.
`start_raw` keeps the original timestamp strings. Sample times are calculated
from block starts and the sampling rate. If a recording contains padding or
a sensor takes time to settle, the timestamps alone cannot identify the
first usable signal.

# ndf2edf

Creating EDF based on multiple NDF. 
