# GCOMS2 Forcing Generation
 `<DOMNAM>`= e.g. LBay180
Replace all in this doc for cut-and-paste

---------------------------------------------------------------------------------------------------------------
on livljobs6

```
export DOMNAM=<DOMNAM>
export CONFIG=GCOMS1k
export WORK=/work/$USER/
export WDIR=/projectsa/accord/$CONFIG
export INPUTS=$WDIR/INPUTS
export  OUTPUTS=$WDIR/OUTPUTS
export INPUTS_ARCH=/work/n01/n01/$USER/$CONFIG/INPUTS/
export CDIR_ARCH=/work/n01/n01/$USER/$CONFIG/trunk_NEMOGCM_r8395/CONFIG
export TEMPLATES=$INPUTS/TEMPLATES
export GitTEMPLATES=$WORK/Git/GCOMS1k/STARTFILES/TEMPLATES/
export ORCA0083=$WDIR/DATA_SOURCES/ORCA0083
export JASMINDIR=$WORK/JASMIN/

ln -s $GitTEMPLATES $TEMPLATES

exec ssh-agent $SHELL 
ssh-add ~/.ssh/id_rsa
```

# Tides
```
cd $WORK/nrct/Python
git checkout Generalise-tide-input
vi  $WORK/nrct/Python/pynemo/tide/nemo_bdy_tide3.py
```

```
module load anaconda/2.1.0  # Want python2
source activate new_env
export LD_LIBRARY_PATH=/usr/lib/jvm/jre-1.7.0-openjdk/lib/amd64/server:$LD_LIBRARY_PATH
python setup.py build
export PYTHONPATH=/login/$USER/.conda/envs/new_env/lib/python2.7/site-packages/:$PYTHONPATH
python setup.py install --prefix ~/.conda/envs/new_env
```

```
cd $INPUTS/$DOMNAM
ln -s $DOMNAM\_bathy_meter.nc bathy_meter.nc 
ln -s $DOMNAM\_domain_cfg.nc domain_cfg.nc 
ln -s $ORCA0083/mesh_hgr.nc  .
ln -s $ORCA0083/mesh_zgr_renamed.nc  .
ln -s $ORCA0083/mask.nc  .
```

```
cp $TEMPLATES/local_inputs_feb.ncml  .
cp $TEMPLATES/inputs_dst.ncml .
cat $TEMPLATES/namelist.bdy_fes | sed  "s,__DESTDIR__,$INPUTS/$DOMNAM/,g"  | sed  "s,__DOMNAM__,$DOMNAM,g"   > namelist.bdy
```

```
mkdir -p $INPUTS/$DOMNAM/bdydta/FES_Tides/
pynemo -s namelist.bdy
```

```
ssh  login.archer.ac.uk mkdir -p $INPUTS_ARCH/$DOMNAM/bdydta/FES_Tides/
rsync  -uvt   $INPUTS/$DOMNAM/bdydta/FES_Tides/*.nc  login.archer.ac.uk:$INPUTS_ARCH/$DOMNAM/bdydta/FES_Tides/
```

# Initial Conditions (can do while tides are running)
Livljobs
```
module load  matlab/2016b ; matlab &
```
----------------------------------------------------------------
MATLAB
```
cd /work/jholt/Git/GCOMS1k/STARTFILES/Generate_Forcing/Mfiles/
addpath('/work/jholt/Git/GCOMS1k/STARTFILES/Generate_Domains/Mfiles/');

environment
```

Edit and run 
```
edit make_initialcondition
```
-----------------------------------------------------------------
```
DOMNAM=BLZE12_C1
rsync  -uvt   $INPUTS/$DOMNAM/$DOMNAM*IC*.nc  login.archer.ac.uk:$INPUTS_ARCH/$DOMNAM
```
---------------------------------------------------------------------------------------------------------------
# 3D baroclinic: Livljobs6
------------------------------------------------------------------
Access ORCA0083 data
```
sshfs on LIVLJOBS6 (requires NOCL to add to fuse group)
exec ssh-agent $SHELL
ssh-add ~/.ssh/id_rsa_jasmin

sshfs $USER@jasmin-xfer1.ceda.ac.uk:/gws/nopw/j04/nemo_vol1/ORCA0083-N006/means/   $JASMINDIR/NEMO-ORCA0083-N006/  -o default_permissions,uid=18261,gid=18062,umask=022 -o transform_symlinks
sshfs $USER@jasmin-xfer1.ceda.ac.uk:/gws/nopw/j04/nemo_vol2/ORCA0083-N006/medusa/ $JASMINDIR/NEMO-ORCA0083-N006-2013_2015/  -o default_permissions,uid=18261,gid=18062,umask=022 -o transform_symlinks
sshfs $USER@jasmin-xfer1.ceda.ac.uk:/gws/nopw/j04/nemo_vol5/jdha/ORCA0083-N006-fix/means/ $JASMINDIR/NEMO-ORCA0083-N006-fix-2013  -o default_permissions,uid=18261,gid=18062,umask=022 -o transform_symlinks
```
#To unmount:
```
fusermount -u $JASMINDIR/NEMO-ORCA0083-N006/  
fusermount -u $JASMINDIR/NEMO-ORCA0083-N006-2013_2015/  
fusermount -u $JASMINDIR/NEMO-ORCA0083-N006-fix-2013/
```
------------------------------------------------------------------
Get correct pynemo version
```
module load anaconda/2.1.0  # Want python2
source activate new_env
export LD_LIBRARY_PATH=/usr/lib/jvm/jre-1.7.0-openjdk.x86_64/lib/amd64/server:$LD_LIBRARY_PATH
export PYTHONPATH=/login/$USER/.conda/envs/new_env/lib/python2.7/site-packages/:$PYTHONPATH

cd $WORK/nrct/Python
#if needed to restore before switching branches
#cd pynemo/tide/
#git checkout nemo_bdy_tide3.py
#get 3D branch
git checkout  ORCA0083
git pull
export LD_LIBRARY_PATH=/usr/lib/jvm/jre-1.7.0-openjdk.x86_64/lib/amd64/server:$LD_LIBRARY_PATH
python setup.py build
export PYTHONPATH=/login/$USER/.conda/envs/new_env/lib/python2.7/site-packages/:$PYTHONPATH
python setup.py install --prefix ~/.conda/envs/new_env
#fix 5-day mean check if still needed
```
-------------------------------------------------------------------------
```
cd $INPUTS/$DOMNAM
export PYTHONPATH=/login/$USER/.conda/envs/new_env/lib/python2.7/site-packages/:$PYTHONPATH
export LD_LIBRARY_PATH=/usr/lib/jvm/jre-1.7.0-openjdk.x86_64/lib/amd64/server:$LD_LIBRARY_PATH

#for individual months to 1 year
export YEAR=1995
export MNTH_START=01
export MNTH_STOP=12

cat $TEMPLATES/namelist.bdy_template  \
| sed  "s,__YEAR__,$YEAR,g" \
| sed  "s,__DOMNAM__,$DOMNAM,g"   \
|sed   "s,__MNTH_START__,$MNTH_START,g" \
|sed   "s,__MNTH_STOP__,$MNTH_STOP,g" \
> namelist.bdy

pynemo -s namelist.bdy
```
--------
for many years:
```
$TEMPLATES/run_pynemo_years.scr 1996 2012
```
--------
```
mv bdydta/coordinates.bdy.nc bdydta/$DOMNAM\_coordinates.bdy.nc 
rsync  -uvt   $INPUTS/$DOMNAM/bdydta/*.nc  login.archer.ac.uk:$INPUTS_ARCH/$DOMNAM/bdydta/
```
---------------------------------------------------------------------------------------------------------------
# Atmopsheric Forcing
```
cd $INPUTS/$DOMNAM
export  YEARSTART=2000
export YEARSTOP=2015
export  LONMIN=-4
export  LONMAX=-2.5
export  LATMIN=53
export  LATMAX=54
```

```
cat $TEMPLATES/OFFICIAL_Generate_NEMO_Forcing_NEWERA.py_template  \
| sed  "s,__YEARSTART__,$YEARSTART,g" \
| sed  "s,__YEARSTOP__,$YEARSTOP,g" \
| sed  "s,__LONMIN__,$LONMIN,g" \
| sed  "s,__LONMAX__,$LONMAX,g" \
| sed  "s,__LATMIN__,$LATMIN,g" \
| sed  "s,__LATMAX__,$LATMAX,g" \
> OFFICIAL_Generate_NEMO_Forcing_NEWERA.py
```

```
module load nco/gcc/4.4.2.ncwa
#module load anaconda/2.1.0
module load anaconda/3-2018_12 
source activate new_env 
python OFFICIAL_Generate_NEMO_Forcing_NEWERA.py   #doesnt work on livljobs8
```

```
ssh login.archer.ac.uk mkdir $INPUTS_ARCH/$DOMNAM/metdta/

rsync  -uvt $INPUTS/$DOMNAM/metdta/* login.archer.ac.uk:$INPUTS_ARCH/$DOMNAM/metdta/
```
-----------------------------------------------------------------------------------------------
On ARCHER

```
export CONFIG=GCOMS1k
export WORK=/work/n01/n01
export WDIR=$WORK/$USER/$CONFIG
export INPUTS=$WDIR/INPUTS
export TEMPLATES=$INPUTS/TEMPLATES
#export CDIR=$WDIR//trunk_NEMOGCM_r8395/CONFIG
#export TDIR=$WDIR//trunk_NEMOGCM_r8395/TOOLS
export CDIR=$WDIR//trunk_NEMOGCM_v4.0.2/CONFIG
export TDIR=$WDIR//trunk_NEMOGCM_v4.0.2/TOOLS

export DOMNAM=<DOMNAM> #eg LBay180
export  YEARSTART=2000

#need to make INPUTS/TEMPLATES directory in install.
#contains:
#domain_namelist_cfg
#namelist_reshape_bicubic_atmos_template
#namelist_reshape_bilin_atmos_template
```

```
cd $INPUTS/$DOMNAM

-----------------------------------------------------------------
cat $TEMPLATES/namelist_reshape_bilin_atmos_template \
| sed  "s,__YEARSTART__,$YEARSTART,g" \
| sed  "s,__DOMNAM__,$DOMNAM,g" \
> namelist_reshape_bilin_atmos

cd $INPUTS/$DOMNAM
cat $TEMPLATES/namelist_reshape_bicubic_atmos_template \
| sed  "s,__YEARSTART__,$YEARSTART,g" \
| sed  "s,__DOMNAM__,$DOMNAM,g" \
> namelist_reshape_bicubic_atmos
```
------------------------------------------------------------------
```
ln  -s  $DOMNAM\_coordinates.nc coordinates.nc

export PATH=$PATH:$TDIR/WEIGHTS/
rm remap_nemo_grid_atmos.nc  remap_data_grid_atmos.nc data_nemo_bilin_atmos.nc
#rm metdta/weight*
scripgrid.exe  namelist_reshape_bilin_atmos
scrip.exe      namelist_reshape_bilin_atmos
scripshape.exe namelist_reshape_bilin_atmos

scripgrid.exe  namelist_reshape_bicubic_atmos
scrip.exe      namelist_reshape_bicubic_atmos
scripshape.exe namelist_reshape_bicubic_atmos

cd metdta
ln -s  weights_era5_$DOMNAM\_bicubic.nc weights_bicubic_atmos.nc
ln -s  weights_era5_$DOMNAM\_bilin.nc weights_bilinear_atmos.nc
```
---------------------------------------------------------------------------------------------------------------
# Rivers 
```
module load  matlab/2016b ; matlab &
vi $INPUTS/$DOMNAM/$DOMNAM\_rivermouths.txt
```
----------------------------------------------------------------
MATLAB
```
cd /work/jholt/Git/GCOMS1k/STARTFILES/Generate_Forcing/Mfiles/
addpath('/work/jholt/Git/GCOMS1k/STARTFILES/Generate_Domains/Mfiles/');
```
run
``
river_forcing.m
```
-----------------------------------------------------------------
```
rsync  -uvt $INPUTS/$DOMNAM/$DOMNAM\_riv*.nc login.archer.ac.uk:$INPUTS_ARCH/$DOMNAM/
```
----------------------------------------------------------------------------------
