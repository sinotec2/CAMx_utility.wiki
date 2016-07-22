###目的    
本程式針對同一時間範圍之[CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)格式檔案，進行加總與平均，這些檔案可以是來自不同污染源方案的個別增(減)量、以計算平均的貢獻量，或者是整合不同氣象條件的模式模擬結果。　     
###使用    
    mavrg FILE1 FILE2 ... resultFile    
    (最多15個輸入檔)
###結果檔案        
[`mavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/mavrg.f)執行結果只會產生一個檔，檔名即為*resultFILE*，亦為[CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)格式檔案。    
###使用範例    
>
...    
 
###平行化版本    
目前版本[mavrg.f](https://github.com/sinotec2/CAMx_utility/blob/master/mavrg.f)已經是平行化版本。    
###注意    
由於程式並沒有針對開始、結束時間進行檢查，因此每一個輸入檔的時間必須完全一樣，否則會出現問題。    