# Simulating Observations
## 0. Info
```
/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run/tools
/scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw/@CDUMP@.t00z.@PDY@.atm.nemsio/
/NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/drwsim_obs/simbufr_nexrad_2018092300-2018093000.tar
```


## 1. Set up the simulator.

``` diff
cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
vi namelist

&drw
datatype='NEMSIO', !NEMSIO

l4denvar=.false.,   ! logical for simulating obs for 4d ensemble var.
ntime=1,           ! number of times in nc file (1 for 3d; 7 for 4d)
network='nexrad',  ! nexrad, austrailia, europe, etc.
staid='all',
ithin=1,           ! Gate thinning frequency for RW obs (must be >=1).
                   ! 250-m * ithin = new gate spacing. (e.g., ithin=20 -> 5-km)

mintilt=0.5,       ! Only use tilt angles >= mintilt [degrees]
maxtilt=20.0,      ! Only use tilt angles <= maxtilt [degrees]
maxobrange=100000, ! maximum distance from radar for observation creation [meters]
minobrange=0,      ! minimum distance from radar for observation creation [meters]
azimuths=360.,     ! number of azms to create over a 360-deg circle.
use_dbz=.true.,    ! use simulated dbz to determine where to simulate radial winds
use_w=.true.,      ! use simulated vertical velocity and include w in observation operator.
mindbz=-5.0,       ! minimum dbz threshold. set to -999 if you want radar winds everywhere.
gatespc=250.,      ! level1 radial resolution [meters]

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
sigma_err=1.4142,   ! prescribed observation error standard deviation (this number squared is variance).

test_random_number_gen=.false., ! test the random number gerator for simulated ob error.
check_err=.false.,  ! check the simulated error mean and standard deviation.
/

&NIO
datapath='/scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw/@CDUMP@.t00z.@PDY@.atm.nemsio/'
filename6='@filename6@',
/
```

### Download Nature simulation files.
``` diff
cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run/tools
vi getNatureFiles.ksh
+ valtime=2018092300 #20180923-20180930

ksh getNatureFiles.ksh
```

### Run the simulator
``` diff
cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
vi run.ksh
+ FHMIN_GFS=0  # 0,24,48,72, 96,120,144,168
+ FHMAX_GFS=23  #23,47,71,95,119,143,167,171
+ FHOUT_GFS=1
+ FHOUT_GDAS=1

ksh run.ksh
```
Run time: [00:35 min]

## 2. Output
Four new directories are created:
* `simbufr` [contains the observation bufr files.]
* `simsetup` [contains the setup scripts for each analysis time.]
* `simnml` [contains the namelists for each analysis time.]
* `simlog` [contains the log files.]

## 3. Archive

```
cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/drwsim_obs/simbufr_nexrad_2018092300-2018093000.tar simbufr
```