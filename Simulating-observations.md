# Simulating Observations
## 0. Info
```
/scratch2/NCEPDEV/fv3-cam/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
/scratch2/NCEPDEV/fv3-cam/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run/tools
/scratch2/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw/@CDUMP@.t00z.@PDY@.atm.nemsio/
/NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/drwsim_obs/simbufr_nexrad_2018092300-2018093000.tar
```


## 1. Set up the simulator.

``` diff
cd /scratch2/NCEPDEV/fv3-cam/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
vi namelist

&drw
data_in_type='NEMSIO', !NEMSIO
data_out_type='f90',   !bufr OR f90 (unformatted fortran binary)

l4denvar=.fasle.,  ! logical for simulating obs for 4d ensemble var. One file per 6 hour time window.
ntime=1,           ! number of times in nc file (1 for 3d; 7 for 4d)
network='global',  ! nexrad, austrailia, europe, etc.
staid='all',

mintilt=0.5,       ! Only use tilt angles >= mintilt [degrees]
maxtilt=20.0,      ! Only use tilt angles <= maxtilt [degrees]
maxobrange=100000, ! maximum distance from radar for observation creation [meters]
minobrange=0,      ! minimum distance from radar for observation creation [meters]
azimuths=360.,     ! number of azms to create over a 360-deg circle.
use_dbz=.true.,    ! use simulated dbz to determine where to simulate radial winds
use_w=.true.,      ! use simulated vertical velocity and include w in observation operator.
mindbz=10.0,       ! minimum dbz threshold. set to -999 if you want radar winds everywhere.
gatespc=13000.,      ! level1 radial resolution [meters] (usually 250.)


diagprint=.true.,
diagverbose=1,

radarcsv='radar_sim_dev.csv',

!from: WSR-88D Volume Coverage Pattern (VCP) Improvement Initiatives
!vcpid options: 11,12,21,31,32,35,80,90,121,211,212,215,221,998,999
vcpid=212,
/

&simoberr
gen_ob_err=.true.,  ! logical for generating observation error
rand_err=.false.,   ! false for reproducible results. errors are still "random"
mean_err=0.,        ! prescribed observation error mean
sigma_err=1.0000,   ! prescribed observation error standard deviation (this number squared is variance).

test_random_number_gen=.false., ! test the random number gerator for simulated ob error.
check_err=.false.,  ! check the simulated error mean and standard deviation.
/

&NIO
!datapath='/scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw/@CDUMP@.t00z.@PDY@.atm.nemsio/',
datapath='/scratch1/NCEPDEV/stmp2/Donald.E.Lippi/fv3gfs_dl2rw/@CDUMP@.t00z.@PDY@.atm.nemsio/',
filename_tm00='@filename_tm00@',
!filename_tm01='@filename_tm01@',
!filename_tm02='@filename_tm02@',
!filename_tm03='@filename_tm03@',
!filename_tm04='@filename_tm04@',
!filename_tm05='@filename_tm05@',
/
```
### Run the simulator & download nature simulation files.
``` diff
cd /scratch2/NCEPDEV/fv3-cam/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
vi run.ksh
#### METHOD 2 ##########
tasks=""
tasks="getNatureFiles000-023_0923.ksh                    "
#tasks="getNatureFiles024-047_0924.ksh run000-023_0923.ksh"
#tasks="getNatureFiles048-071_0925.ksh run024-047_0924.ksh"
#tasks="getNatureFiles072-095_0926.ksh run048-071_0925.ksh"
#tasks="getNatureFiles096-119_0927.ksh run072-095_0926.ksh"
#tasks="getNatureFiles120-143_0928.ksh run096-119_0927.ksh"
#tasks="getNatureFiles144-167_0929.ksh run120-143_0928.ksh"
#tasks="getNatureFiles168-171_0930.ksh run144-167_0929.ksh"
#tasks="                               run168-171_0930.ksh"
```

## 2. Output
Four new directories are created:
* `simbufr` [contains the observation bufr files. - not used]
* `simf90` [contains the observation fort files files.]
* `simsetup` [contains the setup scripts for each analysis time.]
* `simnml` [contains the namelists for each analysis time.]
* `simlog` [contains the log files.]

## 3. Archive

```
cd /scratch2/NCEPDEV/fv3-cam/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/drwsim_obs/simbufr_nexrad_2018092300-2018093000.tar simbufr
```