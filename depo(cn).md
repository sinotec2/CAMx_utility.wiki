###目的    
CAMx模擬沉降量輸出結果的後處理程式。由於程式輸出物質種類非常繁雜，所有物質皆有乾沉降速率(_DV)、乾沉降量(_DD)、濕沉降量(_WD)、以及液態水中濃度(_LC)等4組，共NOSPEC x 4個變數，因此有必要進行篩選及整併。    
整合結果包括硫、氮及總酸沉降3者之乾沉降(_DD)、濕沉降(_WD)、以及乾與濕之總沉降量(_TD)(kg/ha/hr)，以及3者之液態水中濃度(10^(-6)eq/liter)(_LC)等4組共12項變數。　       
###使用    
    depo FILE    
###結果檔案        
`depo`執行結果只會產生一個檔，檔名為*FILE***D**，亦為[CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)格式檔案。    
###使用範例    
>
[kuang@master con09]$ ls \*depn\* -lrt    
-rw-rw-r-- 1 kuang kuang 5376915132 Jun 27 04:57 1009_bs.depn.grd02    
[kuang@master con09]$ [`pick`](https://github.com/sinotec2/CAMx_utility/blob/master/pick_avrg.f) 1009_bs.depn.grd02    
 1009_bs.depn.grd02    
 BEG & END jules:       10243       10273    
 BEG & END dates:      100831      100930    
 BEG & END times:          20          20    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000              83         137           1           2    
           0   10.00000       40.00000      0.0000000E+00    
   1NO_DV   2NO2_DV   3O3_DV   4SO2_DV   5NH3_DV   6PNO3_DV   7PSO4_DV   8PNH4_DV   9POA_DV  10PEC_DV  11FPRM_DV      
...
158TOL_LC 159XYL_LC 160PRPA_LC 161BENZ_LC 162ETHY_LC 163ACET_LC 164KET_LC    
[kuang@master con09]$ `depo` 1009_bs.depn.grd02    
 1009_bs.depn.grd02    
 1009_bs.depn.grd02D    
[kuang@master con09]$ ls \*depn\* -lrt    
-rw-rw-r-- 1 kuang kuang 5376915132 Jun 27 04:57 1009_bs.depn.grd02    
-rw-rw-r-- 1 kuang kuang  393449212 Jul 15 15:18 1009_bs.depn.grd02**D**    
[kuang@master con09]$ [`pick`] (https://github.com/sinotec2/CAMx_utility/blob/master/pick_avrg.f) 1009_bs.depn.grd02**D**    
 1009_bs.depn.grd02**D**    
 BEG & END jules:       10243       10273    
 BEG & END dates:      100831      100930    
 BEG & END times:          20          20    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000              83         137           1           2    
           0   10.00000       40.00000      0.0000000E+00    
   1PSO4_DD   2PNO3_DD   3SnN _DD   4PSO4_WD   5PNO3_WD   6SnN _WD   7PSO4_LC   8PNO3_LC   9SnN _LC  10PSO4_TD  11PNO3_TD  12SnN _TD    

###平行化版本    
目前版本[depo.f](https://github.com/sinotec2/CAMx_utility/blob/master/depo.f)已經是平行化版本。    
###注意    
由於沉降量一般指一段時間的累積量，而CAMx模擬結果是逐時值，且`depo`並未修改時間之單位，因此也是逐時的累積值。在後續處理上，應予以累加。    