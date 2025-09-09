# Executive Summary

**Best model**: logreg
- CV ROC AUC: 0.6900901939067916
- CV PR AUC:  0.3861781293144689
- Val ROC AUC: 0.7004891268453665
- Val PR AUC:  0.3918171660932951

**Thresholds (test)**:
- Cost-min threshold: 0.02
- Recall-constrained (>=0.65): 0.23994577496610936
- Test ROC AUC: 0.6593237880073881
- Test PR AUC:  0.4089094519544622

**Top features (permutation importance)**:
                 Unnamed: 0        0
     location_northing_osgr 0.060438
       number_of_casualties 0.050947
                  longitude 0.030917
         generic_make_model 0.021380
               police_force 0.011812
      location_easting_osgr 0.011040
    local_authority_highway 0.007426
vehicle_leaving_carriageway 0.006972
        pedestrian_location 0.006159
                speed_limit 0.005766

**Fairness snapshot (TPR by group)**:
              TPR
group            
age          1.00
imd          1.00
sex          1.00
urban_rural  0.75

**Premium sensitivity (mean/p50/p90)**
 severity  margin        mean        p10         p50         p90
     2500    0.05  908.929583 431.918835  839.483395 1431.293154
     2500    0.10  943.888413 448.531098  871.771218 1486.342891
     2500    0.20 1013.806074 481.755624  936.346863 1596.442364
     3500    0.05 1272.501416 604.686370 1175.276753 2003.810415
     3500    0.10 1321.443779 627.943538 1220.479705 2080.880047
     3500    0.20 1419.328503 674.457874 1310.885609 2235.019310
     5000    0.05 1817.859166 863.837671 1678.966790 2862.586308
     5000    0.10 1887.776827 897.062197 1743.542435 2972.685781
     5000    0.20 2027.612147 963.511248 1872.693727 3192.884728

**Affordability table saved**: reports/affordability_by_decile.csv
