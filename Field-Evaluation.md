Codes used for field growth analysis

```
west_tea_growth_0320026$year=as.factor(west_tea_growth_0320026$year)
west_tea_growth_0320026$clone=as.factor(west_tea_growth_0320026$clone)
```
### Year 2024 Tea Growth Data
```
set1 <- subset(west_tea_growth_0320026, year == "March_2024")
```
```
model1_3 <- aov(pgi_total ~ clone , data = set1)
summary(model1_3) 
```
```
Df Sum Sq Mean Sq F value  Pr(>F)    
clone         9  30880    3431   4.868 1.8e-05 ***
Residuals   108  76123     705                    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
```
model1_3_ht <- aov(ht_cm ~ clone , data = set1)
 summary(model1_3_ht)
```
```
 Df Sum Sq Mean Sq F value   Pr(>F)    
clone         9   5644   627.1   4.474 5.28e-05 ***
Residuals   108  15137   140.2                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
```
model1_3_ca <- aov(canopy_area_cm_sq. ~ clone , data = set1)
summary(model1_3_ca)
```

```
             Df   Sum Sq Mean Sq F value  Pr(>F)   
clone         9  8131066  903452   3.094 0.00241 **
Residuals   108 31532703  291969                   

Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```
## Mean Comparisons using LSD test
```
(pgi_total_3=LSD.test(model1_3, "clone", p.adj = "none"))
```

```
(ht_1=LSD.test(model1_3_ht, "clone", p.adj = "none"))
```

```
(ca_1=LSD.test(model1_3_ca, "clone", p.adj = "none"))
```

### Mean Values for Set 1, PGI_total, ht and Canopy Area

```
$groups
           pgi_total groups 
Tetraclone 141.51250      a
UGA19      139.81538     ab
Yunnan     128.68056    abc
Assamica   122.10000   abcd
UGA90      121.70000   abcd
MSClone    113.28000   bcde
UGA47      112.53846    cde
UGA68       99.26000     de
UGA52       95.97500     de
Rosea       90.09167      e
```
```
$groups
              ht_cm groups
UGA19      65.28462      a
Yunnan     63.83333      a
Tetraclone 63.78688     ab
UGA90      60.02500    abc
UGA47      57.53846   abcd
Assamica   52.80000   bcde
UGA52      52.75000   bcde
MSClone    50.00000    cde
UGA68      46.48000     de
Rosea      45.11667      e
```
```
$groups
           canopy_area_cm_sq. groups
Tetraclone          1235.7106      a
UGA19                902.0300     ab
Assamica             795.5017    abc
MSClone              726.3060    abc
Yunnan               708.4750     bc
UGA90                641.4625     bc
UGA47                511.3900     bc
UGA68                458.5260     bc
Rosea                330.0342      c
UGA52                324.9000      c
```
### Year 2025 Tea Growth Data
```
set2 <- subset(west_tea_growth_0320026, year == "March_2025")
```
```
model1_2 <- aov(pgi_total ~ clone , data = set2)
summary(model1_2)
```
```
model1_2_ht <- aov(ht_cm ~ clone , data = set2)
summary(model1_2_ht) 
```
```
model1_2_ca <- aov(canopy_area_cm_sq. ~ clone , data = set2)
summary(model1_2_ca)
```
### Anova table of total pgi, ht, and canooy area, respectively

```
 Df Sum Sq Mean Sq F value   Pr(>F)    
clone        9  84984    9443   4.412 0.000122 ***
Residuals   74 158387    2140
```
```
Df Sum Sq Mean Sq F value   Pr(>F)    
clone        9  24673  2741.4   10.28 4.19e-10 ***
Residuals   74  19742   266.8    
```
```
Df    Sum Sq  Mean Sq F value Pr(>F)   
clone        9  97271476 10807942   2.955 0.0047 **
Residuals   74 270624761  3657091
```
### LSD Test
```
(pgi_total_2025=LSD.test(model1_2, "clone", p.adj = "none"))
(ht_2025=LSD.test(model1_2_ht, "clone", p.adj = "none"))
(ca_2025=LSD.test(model1_2_ca, "clone", p.adj = "none"))
```
### Means values of pgi_total, ht, and canopy area of year 2025
```
$groups
           pgi_total groups
MSClone     310.7000      a
UGA19       285.2750     ab
UGA90       274.6500    abc
UGA47       268.6167   abcd
Yunnan      250.8293    bcd
Tetraclone  228.2900    cde
UGA52       224.5667     de
Assamica    223.5200     de
UGA68       197.8000      e
Rosea       187.7100      e
```
```
$groups
              ht_cm groups
UGA90      116.5225      a
UGA47      114.9350      a
UGA19      114.3000      a
Yunnan     105.4523      a
MSClone    104.1400     ab
UGA52       90.8050     bc
Tetraclone  87.3125     bc
Assamica    81.7880     bc
UGA68       73.0250     cd
Rosea       63.7540      d
```
```
$groups
           canopy_area_cm_sq. groups
MSClone              8422.623      a
UGA19                5704.256      b
UGA90                4872.015     bc
Yunnan               4703.373     bc
UGA47                4673.632    bcd
Tetraclone           3998.203    bcd
Assamica             3861.174    bcd
UGA52                3697.395    bcd
UGA68                3124.860     cd
Rosea                2999.503      d
```

### Year 2026 Tea Growth Data
```
set3 <- subset(west_tea_growth_0320026, year == "March_2026")
```
```
model1_3_pgi <- aov(pgi_total ~ clone , data = set3)
summary(model1_3_pgi)
```
```
model1_3_ht <- aov(ht_cm ~ clone , data = set3)
summary(model1_3_ht) 
```
```
model1_3_ca <- aov(canopy_area_cm_sq. ~ clone , data = set3)
summary(model1_3_ca)
```
### Anova of Year 2026
```
  Df Sum Sq Mean Sq F value   Pr(>F)    
clone        9 139553   15506   10.42 4.46e-10 ***
Residuals   71 105672    1488        
```
### Mean comparisons Year 2026
```
(pgi_total_2026=LSD.test(model1_3_pgi, "clone", p.adj = "none"))
```

```
$groups
           pgi_total groups
MSClone     434.3400      a
UGA19       365.1250      b
UGA90       348.2975      b
UGA47       339.0900     bc
Tetraclone  330.6233    bcd
Yunnan      310.4824     cd
UGA52       289.1367     de
Assamica    288.5440     de
UGA68       254.3175      e
Rosea       251.6280      e
```

## Height 2026
```
 Df Sum Sq Mean Sq F value   Pr(>F)    
clone        9  36192    4021   18.43 2.26e-15 ***
Residuals   71  15492     218    
```

```
(ht_2026=LSD.test(model1_3_ht, "clone", p.adj = "none"))
```

```
$groups
              ht_cm groups
MSClone    161.7133      a
UGA47      155.3633      a
UGA90      151.4475     ab
UGA19      136.8425     bc
Tetraclone 135.8900    bcd
Yunnan     124.9064     cd
UGA52      119.8033      d
Assamica   100.5840      e
UGA68       93.6625      e
Rosea       90.1700      e
```
## Canopy area 2026
```
 Df    Sum Sq  Mean Sq F value   Pr(>F)    
clone        9 297726958 33080773   5.772 5.45e-06 ***
Residuals   71 406911046  5731141     
```

```
(ht_2026=LSD.test(model1_3_ca, "clone", p.adj = "none"))
```

```
$groups
           canopy_area_cm_sq. groups
MSClone             14590.422      a
UGA19                9814.339      b
UGA90                7609.311     bc
Tetraclone           7396.534    bcd
Yunnan               6981.411     cd
Assamica             6790.626     cd
UGA47                6650.125     cd
UGA52                5663.921     cd
UGA68                5210.503     cd
Rosea                5106.943      d
```
## SE
```
librar(Rmsic)
(pgi_total_b <- summarySE(set2, measurevar="pgi_total", groupvars=c("clone")))
(pgi_total_c <- summarySE(set3, measurevar="pgi_total", groupvars=c("clone")))
(pgi_total_a <- summarySE(set1, measurevar="pgi_total", groupvars=c("clone")))
```
```
     clone  N pgi_total       sd        se        ci
1    Assamica  6 122.10000 22.38464  9.138490 23.491236
2     MSClone  5 113.28000 34.34781 15.360807 42.648438
3       Rosea 12  90.09167 13.74002  3.966402  8.729991
4  Tetraclone 16 141.51250 52.48614 13.121534 27.967888
5       UGA19 13 139.81538 10.36620  2.875066  6.264231
6       UGA47 13 112.53846 18.00322  4.993195 10.879236
7       UGA52  4  95.97500 12.22221  6.111107 19.448269
8       UGA68  5  99.26000 21.28387  9.518435 26.427412
9       UGA90  8 121.70000 19.48758  6.889899 16.292023
10     Yunnan 36 128.68056 20.97804  3.496340  7.097948
> (pgi_total_b <- summarySE(set2, measurevar="pgi_total", groupvars=c("clone")))
        clone  N pgi_total       sd        se       ci
1    Assamica  5  223.5200 31.94561 14.286511 39.66571
2     MSClone  3  310.7000 27.88602 16.100000 69.27271
3       Rosea 10  187.7100 25.60427  8.096782 18.31619
4  Tetraclone  4  228.2900 59.44702 29.723511 94.59348
5       UGA19  8  285.2750 29.38069 10.387643 24.56287
6       UGA47  6  268.6167 36.28076 14.811559 38.07432
7       UGA52  6  224.5667 41.25398 16.841866 43.29339
8       UGA68  4  197.8000 40.60837 20.304187 64.61698
9       UGA90  8  274.6500 27.81772  9.835050 23.25620
10     Yunnan 30  250.8293 60.10065 10.972827 22.44195
> (pgi_total_c <- summarySE(set3, measurevar="pgi_total", groupvars=c("clone")))
        clone  N pgi_total       sd        se       ci
1    Assamica  5  288.5440 21.14464  9.456171 26.25454
2     MSClone  3  434.3400  0.00000  0.000000  0.00000
3       Rosea 10  251.6280 31.43719  9.941313 22.48881
4  Tetraclone  6  330.6233 38.09718 15.553108 39.98054
5       UGA19  8  365.1250 31.42540 11.110556 26.27229
6       UGA47  6  339.0900 33.80205 13.799628 35.47307
7       UGA52  6  289.1367 26.02312 10.623896 27.30959
8       UGA68  4  254.3175 50.76162 25.380810 80.77307
9       UGA90  8  348.2975 37.09338 13.114491 31.01084
10     Yunnan 25  310.4824 47.59144  9.518288 19.64478
```







