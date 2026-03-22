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
### Anova table of total pgi, ht and canooy area respectively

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

### Year 2026 Tea Growth Data
```
set3 <- subset(west_tea_growth_0320026, year == "March_2026")
```
```
model1_3_pgi <- aov(pgi_total ~ clone , data = set2)
summary(model1_3_pgi)
```
```
model1_3_ht <- aov(ht_cm ~ clone , data = set2)
summary(model1_3_ht) 
```
```
model1_3_ca <- aov(canopy_area_cm_sq. ~ clone , data = set2)
summary(model1_3_ca)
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













