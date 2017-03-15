# Download
You can get the last version of the toolbox from the git repository:

    git clone https://github.com/obidam/pcm.git

# Dependencies
At this time, the PCM Matlab toolbox relies on the [Netlab Neural Network Software, version 3.3](http://www.aston.ac.uk/eas/research/groups/ncrg/resources/netlab/). It is included in the PCM distrib under the `src` folder.

# Install
Simply ensure that you have the PCM Matlab toolbox (`src`) and its dependencies (`lib`) folders on your Matlab path !

If you used the above checkout, yo have to add to your path:

    addpath(fullfile('pcm','matlab','src'));
    addpath(fullfile('pcm','matlab','lib','netlab3_3'));

# Usage
Here are scripts to introduce you with the toolbox

## Example 1: Classify a single profile

    % Load a classification model structure:
    PCM = pcmload('Argo-NATL-PCM-model.nc'); % Netcdf file can be downloaded here: http://doi.org/10.17882/47106

    % Load an Argo profile (using the LOPS-Argo Matlab library):
    [Co,Dim] = libargo.read_netcdf_allthefile('6900828_prof.nc');
    pres = Co.pres_adjusted.data(10,:);
    dpt  = -(pres(:)*1.019716); % % Convert pressure to depth (rough approximation for demonstration purpose only)
    temp = Co.temp_adjusted.data(10,:)';

    % Classify the new Argo profile:
    [POST LABEL] = pcmpredict(PCM,dpt,temp) % Note that dpt and temp MUST be (z,:)

Note that the above script use the LOPS-Argo Matlab toolbox to load the Argo netcdf data:

    addpath('forge-lpoargo'); % svn checkout https://forge.ifremer.fr/svn/lpoargo/projects/matlab forge-lpoargo

## Example 2: Classify a gridded field

    % Load a classification model structure:
    PCM = pcmload('Argo-NATL-PCM-model.nc'); % Netcdf file can be downloaded here: http://doi.org/10.17882/47106

    % Load ISAS snapshot
    ncfile = 'NRTOAGL01_20161015_fld_TEMP.nc'; % ISAS OI DATA can be downloaded here: http://doi.org/10.17882/45945
    temp = ncread(ncfile,'TEMP'); % lon/lat/dpt
    temp = permute(temp,[3 2 1]); % Because PCM works in dpt/lat/lon
    dpth = -double(ncread(ncfile,'depth')); % Because PCM work with negatively defined depth axis
    lat  = ncread(ncfile,'latitude');
    lon = ncread(ncfile,'longitude');

    % Mask data that can be classified (defined over a depth range similar than the PCM):
    MASK = repmat(dpth,[1 length(lat) length(lon)]);
    MASK(isnan(temp)) = 0; MASK = squeeze(min(double(MASK)));
    MASK = double(MASK<min(PCM.DPTmodel));

    % Classify the gridded temperature ISAS field:
    [POST LABELS ACTI PROB] = pcmpredictlatlon(MASK,PCM,dpth,temp);

    % Plot the results:
    figure;
    subplot(2,1,1);pcolor(lon,lat,LABELS);shading flat
    caxis([1 PCM.K]);colormap(jet(PCM.K))

    subplot(2,1,2);pcolor(lon,lat,squeeze(POST(:,:,1)));shading flat
    caxis([0 1]);