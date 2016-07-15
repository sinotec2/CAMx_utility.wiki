###目的    
求取模擬期間內地面最大臭氧小時值、8小時值、以及PM2.5/PM10之最大日平均值，並且每一網格找出最大值，寫成ASCII SURFER GRD檔案，繪製等濃度圖。    
###引數用法    
二種方式擇一：前者只給一檔案名稱，所有模式模擬期間的數據都會用來分析，有可能在最前面初始化過程，數據無法用以分析，因而必須予以捨棄。此時，可以應用第二組引數，在檔名之後，輸送欲分析的開始及結束年、月、日(由當天的0:00分析到23:00)。    

    either:    
    dayavrg ROOT.S.grd02    
    or:    
    dayavrg ROOT.S.grd02 Start_yymmdd End_mmdd    
###結果檔案    
共有臭氧及PM兩組各倆個檔案，檔名分別為    

    o3h_ROOT.grd    臭氧小時最大濃度的2維數據檔，ASCII格式。        
    o38h_ROOT.grd    臭氧8小時最大濃度的2維數據檔，ASCII格式。        
    pm25_ROOT.grd    細懸浮微粒日最大濃度的2維數據檔，ASCII格式。        
    pm10_ROOT.grd    懸浮微粒日最大濃度的2維數據檔，ASCII格式。        
###範例    

    dayavrg1.3b 1009_2linp6f.S.grd02 100901 0930
###座標版本    
為適應底圖的座標系統，此處提供2個`dayavrg`的版本，    

    dayavrg1.3.par.f	UTM版本    
    dayavrg1.3.parG.f	geotic (LL)版本    
後者可以適用在[MeteoInfo](http://www.meteothinker.com/)軟體系統。    
###注意    
1.    按照法規，最大小時與最大日必須取所有模擬期間之前1%值，避免取到不合理的極端值。然而在本版本中，並無此一考量。    
2.    邊界上有時會有不合理值，如0或特定低值，SURFER .grd檔內須將其設為一極大值，以將其切割掉。本版本中也無一考量。   
