# PhasePApy Associator

## phasepapy.associator
 
This python package contains modules for associating 
earthquake phase arrivals.
 
https://github.com/austinholland/PhasePApy
 
 
Package Contents
      	 	
* assoc1D
* assoc3D
* func1D
* func3D
* plot1D
* plot3D
* search
* tables1D
* tables3D
* tt_stations_1D
* tt_stations_3D

## phasepapy.associator.assoc1D

### Classes 
**class LocalAssociator(builtins.object)**
The 1D Associator associate picks with travel time curve of 1D velocity of fixed hypocenter depth.
 
Methods defined here:

**__init__(self, db_assoc, db_tt, max_km=350, aggregation=1, aggr_norm='L2', assoc_ot_uncert=3, 
nsta_declare=3, cutoff_outlier=30, loc_uncert_thresh=0.2)***

Parameters:
db_assoc: associator database
db_tt: travel time table database
max_km: maximum distance of S-P interval in distance
aggregation: the coefficient multiplied to minimum travel time
aggr_norm: L2: median; L1: mean
assoc_ot_uncert: origin time uncertainty window
nsta_declare: minimum station number to declare a earthquake
cutoff_outlier: the outlier cut off distance in km
loc_uncert_thresh: location uncertainty in degree

**associate_candidates(self)**

Associate all possible candidate events by comparing the projected origin-times.

**comb(self, tt)**

create the combinations from different stations

**id_candidate_events(self)**

Create candidate events.

**single_phase(self)**
Associate single phases that match origin time and location estimate
 
### Functions
      	 	
**datetime_statistics(dt_list, norm='L2')**

Calculate the mean and standard deviations in seconds of 
a list of datetime values.

**locating(guess, *args)**

locating function is to sum all the distance difference between the iterating guess distance and circle radius; args format is (lon, lat, d_km, sta, delta)

**outlier_cutoff(matches, location, cutoff_outlier)**

**pick_cluster(session, picks, pickwindow, pickaveraging_norm, counter)**

Cluster picks from different components on the same station.

**residual(location, args)**
residual function, location is the median
 lon and lat, args format is (lon, lat, d_km, sta, delta)

**residuals_minimum(location, args)**

The only difference with locating function is a * before args. This function return the minimum residual.

## phasepapy.associator.plot1D
### Classes

 
**class Plot(builtins.object)**

Methods defined here:

**__init__(self, db_assoc, db_tt)**

**cluster_plot(self, assoc_ot_uncert=3)**

**distance_singlephase(self, phase, time)**

**single_d_km(session,s_p)**

Look up the distance for an singel phase travel observation and return the closest value
stored in the travel-time table
 
Returns the closest tt_object,s_p_difference

**event_plot(self, assoc_id, west=-104.5, east=-94, south=33.5, north=37.5, deltalon=1.0, deltalat=1.0)**

Plot all the circles, stations, location and residual distribution on one map by calling the event number after the event been associated.

**section_plot(self, assoc_id, files, seconds_ahead=5, record_length=100, channel='Z')**

## phasepapy.associator.tables1D
This module defines the SQLAlchemy ORM class-table definitions for the different data classes.

### Class Pick
    __tablename__="picks"
    id=Column(Integer,primary_key=True)
    sta=Column(String(5))
    chan=Column(String(3))
    net=Column(String(2))
    loc=Column(String(2))
    time=Column(DateTime)
    snr=Column(Float)
    phase=Column(String(1))
    uncert=Column(Float)
    polarity=Column(String(1))
    locate_flag=Column(Boolean)
    assoc_id=Column(Integer)
    modified_id=Column(Integer)
    t_create=Column(DateTime)
  
### Class PickModified
    __tablename__="picks_modified"
    id=Column(Integer,primary_key=True)
    sta=Column(String(5))
    chan=Column(String(3))
    net=Column(String(2))
    loc=Column(String(2))
    time=Column(DateTime)
    phase=Column(String(1))
    error=Column(Float)
    locate_flag=Column(Boolean)
    assoc_id=Column(Integer)
  
### Class Candidate
    __tablename__="candidate"
    id=Column(Integer,primary_key=True)
    ot=Column(DateTime)
    sta=Column(String(5))
    d_km=Column(Float)
    delta=Column(Float)
    weight=Column(Float)
    # P and S travel times are not completely necessary because they can be calculated but simpler to save
    tp=Column(DateTime)
    p_modified_id=Column(Integer)  # modified pick ID
    ts=Column(DateTime)
    s_modified_id=Column(Integer)  # modified pick ID
    locate_flag=Column(Boolean)
    assoc_id=Column(Integer)
  
### Class Associated
    __tablename__="associated"
    id=Column(Integer,primary_key=True)
    ot=Column(DateTime)
    ot_uncert=Column(Float)
    latitude=Column(Float)
    longitude=Column(Float)
    loc_uncert=Column(Float)
    nsta=Column(Integer)
    t_create=Column(DateTime)
    t_update=Column(DateTime)       
    
## phasepapy.associator.assoc3D

### Class LocalAssociator
   	The 3D Associator associate picks with travel time curve of 3D velocity.
 
**Methods defined here:**

**__init__(self, db_assoc, db_tt, max_km=350, aggregation=1, aggr_norm='L2', assoc_ot_uncert=3, nsta_declare=3, nt=31, np=41, nr=5)**

Parameters:

* db_assoc: associator database
* db_tt: travel time table database
* max_km: maximum distance of S-P interval in distance
* aggregation: the coefficient multiplied to minimum travel time
* aggr_norm: L2: mean; L1: median
* assoc_ot_uncert: origin time uncertainty window
* nsta_declare: minimum station number to declare a earthquake
* nt, np, nr: node geometry

**associate_candidates(self)**

Associate all possible candidate events by comparing the projected origin-times.  At
this point we are not dealing with the condition that more picks and candidate events 
could be arriving while we do our event associations.

**comb(self, tt)**

create the combinations from different stations

**id_candidate_events(self)**

Create a set of possible candidate events from our picks table.
Where session is the connection to the sqlalchemy database.
This method simply takes all picks with time differences less than our maximum S-P
times for each station and generates a list of candidate events.

###Functions
      	 	
**datetime_statistics(dt_list, norm='L2')**

mean,std=datetime_statistics(datetime_list)
Calculate the mean and standard deviations in seconds of a list of datetime values

**pick_cluster(session, picks, pickwindow, aggr_norm, counter)**

cleaning up very closed picks on different channels of same station

## phasepapy.associator.plot3D

### Class Plot

Methods defined here:

**__init__(self, db_assoc, db_tt)**

**cluster_plot(self, assoc_ot_uncert=3)**

**event_plot(self, assoc_id, west=-104.5, east=-94, south=33.5, north=37.5, deltalon=1.0, deltalat=1.0)**

Plot all the circles, stations, location and residual distribution on one map by calling the event number after the event been associated.

**section_plot(self, assoc_id, files, seconds_ahead=5, record_length=100, channel='Z')**

### Functions
      	 	
**add_subplot_axes(ax, rect, axisbg='w')**

**equi(m, centerlon, centerlat, radius, *args, **kwargs)**

http://www.geophysique.be/2011/02/20/matplotlib-basemap-tutorial-09-drawing-circles/

**shoot(lon, lat, azimuth, maxdist=None, Radius_earth=6371)**

Shooter Function
Original javascript on http://williams.best.vwh.net/gccalc.htm
Translated to python by Thomas Lecocq

        