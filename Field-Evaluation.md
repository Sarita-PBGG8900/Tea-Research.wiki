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

```
(ht_a <- summarySE(set1, measurevar="ht_cm", groupvars=c("clone")))
        clone  N    ht_cm        sd       se        ci
1    Assamica  6 52.80000  9.247919 3.775447  9.705095
2     MSClone  5 50.00000  9.027735 4.037326 11.209414
3       Rosea 12 45.11667  9.071617 2.618750  5.763831
4  Tetraclone 16 63.78688 20.122806 5.030701 10.722686
5       UGA19 13 65.28462  7.044956 1.953919  4.257225
6       UGA47 13 57.53846  8.562957 2.374937  5.174543
7       UGA52  4 52.75000 14.014873 7.007437 22.300790
8       UGA68  5 46.48000 14.769292 6.605028 18.338499
9       UGA90  8 60.02500 10.147449 3.587665  8.483479
10     Yunnan 36 63.83333 10.346041 1.724340  3.500597
> (ht_b <- summarySE(set2, measurevar="ht_cm", groupvars=c("clone")))
        clone  N    ht_cm        sd        se        ci
1    Assamica  5  81.7880  7.273453  3.252787  9.031185
2     MSClone  3 104.1400  4.399409  2.540000 10.928738
3       Rosea 10  63.7540 15.331448  4.848230 10.967457
4  Tetraclone  4  87.3125 24.656214 12.328107 39.233539
5       UGA19  8 114.3000  7.152061  2.528635  5.979272
6       UGA47  6 114.9350 16.881926  6.892017 17.716495
7       UGA52  6  90.8050 13.813257  5.639239 14.496124
8       UGA68  4  73.0250 14.387106  7.193553 22.893097
9       UGA90  8 116.5225 11.414871  4.035766  9.543071
10     Yunnan 30 105.4523 19.724116  3.601114  7.365106
> (ht_c <- summarySE(set3, measurevar="ht_cm", groupvars=c("clone")))
        clone  N    ht_cm        sd        se        ci
1    Assamica  5 100.5840  4.614139  2.063506  5.729210
2     MSClone  3 161.7133  5.865879  3.386667 14.571651
3       Rosea 10  90.1700 10.859140  3.433961  7.768160
4  Tetraclone  6 135.8900 11.994610  4.896779 12.587572
5       UGA19  8 136.8425  8.739699  3.089950  7.306571
6       UGA47  6 155.3633 16.336499  6.669348 17.144104
7       UGA52  6 119.8033 26.318943 10.744664 27.620037
8       UGA68  4  93.6625 13.771353  6.885676 21.913295
9       UGA90  8 151.4475  9.689882  3.425891  8.100944
10     Yunnan 25 124.9064 17.076041  3.415208  7.048643
```
```
> (ca_a <- summarySE(set1, measurevar="canopy_area_cm_sq.", groupvars=c("clone")))
        clone  N canopy_area_cm_sq.         sd        se        ci
1    Assamica  6           795.5017  308.39602 125.90215 323.64177
2     MSClone  5           726.3060  508.85586 227.56726 631.82800
3       Rosea 12           330.0342   86.29536  24.91133  54.82946
4  Tetraclone 16          1235.7106 1279.34359 319.83590 681.71408
5       UGA19 13           902.0300  202.71469  56.22294 122.49926
6       UGA47 13           511.3900  226.08753  62.70540 136.62333
7       UGA52  4           324.9000  185.99047  92.99523 295.95234
8       UGA68  5           458.5260  151.28777  67.65795 187.84858
9       UGA90  8           641.4625  315.49810 111.54542 263.76302
10     Yunnan 36           708.4750  311.22344  51.87057 105.30286
> (ca_b <- summarySE(set2, measurevar="canopy_area_cm_sq.", groupvars=c("clone")))
        clone  N canopy_area_cm_sq.        sd        se        ci
1    Assamica  5           3861.174 1486.7348  664.8880 1846.0251
2     MSClone  3           8422.623 1954.2441 1128.2833 4854.6114
3       Rosea 10           2999.503  700.1009  221.3914  500.8220
4  Tetraclone  4           3998.203 1670.4242  835.2121 2658.0177
5       UGA19  8           5704.256 1964.8215  694.6693 1642.6319
6       UGA47  6           4673.632 1514.0539  618.1099 1588.9022
7       UGA52  6           3697.395 2135.4889  871.8097 2241.0582
8       UGA68  4           3124.860 1283.9075  641.9537 2042.9833
9       UGA90  8           4872.015 1278.1497  451.8942 1068.5599
10     Yunnan 30           4703.373 2375.8478  433.7685  887.1561
> (ca_c <- summarySE(set3, measurevar="canopy_area_cm_sq.", groupvars=c("clone")))
        clone  N canopy_area_cm_sq.        sd        se       ci
1    Assamica  5           6790.626 1280.6443  572.7215 1590.130
2     MSClone  3          14590.422  631.7838  364.7606 1569.438
3       Rosea 10           5106.943 1418.8959  448.6943 1015.017
4  Tetraclone  6           7396.534 2001.4902  817.1049 2100.435
5       UGA19  8           9814.339 2174.2223  768.7037 1817.695
6       UGA47  6           6650.125 1713.7765  699.6463 1798.498
7       UGA52  6           5663.921 1427.5025  582.7755 1498.072
8       UGA68  4           5210.503 2336.6674 1168.3337 3718.159
9       UGA90  8           7609.311 2614.5325  924.3768 2185.804
10     Yunnan 25           6981.411 3157.0567  631.4113 1303.169
```
```
 ggplot(west_tea_growth_0320026, aes(x = west_tea_growth_0320026$year, y = pgi_total, group = clone, color = clone)) +
     stat_summary(fun = mean, geom = "line", aes(linetype = clone), size = 1) +  # Line for means
     stat_summary(fun = mean, geom = "point", size = 2) +  # Points for means
     labs(title = "",
          x = "Year", y = "Total Plant Growth Index (cm)", font="bold") +
     theme_minimal() +
     theme_bw()+
     theme(axis.text  = element_text(face = "bold", size = 11, color = "black"),
           axis.title = element_text(face = "bold", size = 12),
           legend.title = element_text(face = "bold")) +
     scale_fill_brewer(palette="Dark2")+
     scale_color_manual(values = c("blue", "red","green", "black","purple", "pink","yellow", "magenta","violet", "orange"))
```
## PGI ggplot image 
```
# Total plant growth index of tea clones, March 2024-2026
# Plots group means with standard error bars and LSD letters.

library(ggplot2)

# ---- Data ------------------------------------------------------------------
# Replace this block with: tea <- read.csv("your_file.csv")
tea <- data.frame(
  clone = rep(c("Assamica", "MSClone", "Rosea", "Tetraclone", "UGA19",
                "UGA47", "UGA52", "UGA68", "UGA90", "Yunnan"), times = 3),
  year = rep(c("Mar-24", "Mar-25", "Mar-26"), each = 10),
  pgi = c(122.10, 113.28,  90.09, 141.51, 139.82, 112.54,  95.98,  99.26, 121.70, 128.68,
          223.52, 310.70, 187.71, 228.29, 285.28, 268.62, 224.57, 197.80, 274.65, 250.83,
          288.54, 434.34, 251.63, 330.62, 365.13, 339.09, 289.14, 254.32, 348.30, 310.48),
  group = c("abcd", "abc", "e", "a", "ab", "cde", "de", "de", "abcd", "abc",
            "de", "a", "e", "cde", "ab", "abcd", "de", "e", "abc", "bcd",
            "de", "a", "e", "bcd", "b", "bc", "de", "e", "b", "cd"),
  se = c( 9.14, 15.36,  3.97, 13.12,  2.88,  5.00,  6.11,  9.52,  6.89,  3.45,
         14.29, 16.10,  8.10, 29.72, 10.39, 14.81, 16.84, 20.30,  9.84, 10.97,
          9.46,  1.00,  9.94, 15.60, 11.10, 13.80, 10.62, 25.38, 12.11,  9.52),
  stringsAsFactors = FALSE
)

# Lock the year order so the bars read left to right chronologically.
tea$year <- factor(tea$year, levels = c("Mar-24", "Mar-25", "Mar-26"))

# ---- Plot ------------------------------------------------------------------
dodge <- position_dodge(width = 0.8)

p <- ggplot(tea, aes(x = clone, y = pgi, fill = year)) +
  geom_col(position = dodge, width = 0.7) +
  geom_errorbar(aes(ymin = pgi - se, ymax = pgi + se),
                position = dodge, width = 0.2, linewidth = 0.4) +
  geom_text(aes(y = pgi + se, label = group),
            position = dodge, vjust = -0.6, size = 3) +
  scale_fill_manual(values = c("#B5D4F4", "#378ADD", "#0C447C"),
                    name = "Measurement") +
  scale_y_continuous(limits = c(0, 500),
                     breaks = seq(0, 500, 100),
                     expand = expansion(mult = c(0, 0.02))) +
  labs(x = "Clone", y = "Total plant growth index (cm)") +
  theme_bw(base_size = 12) +
  theme(
    axis.text.x        = element_text(face = "bold", size = 11, colour = "black",
                                      angle = 45, hjust = 1),
    axis.text.y        = element_text(face = "bold", size = 11, colour = "black"),
    axis.title         = element_text(face = "bold", size = 12),
    legend.position    = "top",
    legend.title       = element_text(face = "bold"),
    panel.grid.major.x = element_blank(),
    panel.grid.minor   = element_blank()
  )

print(p)

# ---- Export ----------------------------------------------------------------
ggsave("tea_pgi_plot.png", p, width = 10, height = 6, dpi = 300)
# ggsave("tea_pgi_plot.pdf", p, width = 10, height = 6)  # vector, for journals
```



