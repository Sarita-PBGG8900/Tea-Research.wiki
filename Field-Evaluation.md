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












