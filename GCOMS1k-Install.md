Setup on Archer
'''
ssh jholt@login.archer.ac.uk

export CONFIG=GCOMS1k
export WORK=/work/n01/n01/$USER
export WDIR=$WORK/$CONFIG
export INPUTS=$WDIR/INPUTS
export START_FILES=$WDIR/START_FILES
export CDIR=$WDIR/trunk_NEMOGCM_v4.0.4/cfgs
export TDIR=$WDIR/trunk_NEMOGCM_v4.0.4/tools
export GIT=$WORK/Git/
export TMPLD=$CDIR/$CONFIG/GCOMS1k_templates

module swap PrgEnv-cray PrgEnv-intel
module unload cray-netcdf
module load cray-netcdf-hdf5parallel cray-hdf5-parallel

mkdir $WDIR
mkdir $INPUTS
mkdir $START_FILES
mkdir $GIT

exec ssh-agent $SHELL 
ssh-add ~/.ssh/id_rsa

cd $GIT
git clone https://github.com/NOC-MSM/GCOMS1k.git
'''
