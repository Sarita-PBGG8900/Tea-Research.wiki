```
pollen_diameter$Accession=as.factor(pollen_diameter$Accession)
library(Rmisc)
library(agricolae)
pollen_d<- aov(Pollen_Diamter_um ~ Accession, data = pollen_diameter)
summary(pollen_d)
(p1=LSD.test(pollen_d, "Accession", p.adj = "none"))
(se1 <- summarySE(pollen_diameter, measurevar="Pollen_Diamter_um", groupvars=c("Accession")))
```
```
 Df Sum Sq Mean Sq F value Pr(>F)    
Accession     5   8977  1795.4    61.1 <2e-16 ***
Residuals   243   7141    29.4                   
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Accession  N Pollen_Diamter_um       sd        se       ci
1       Dave-Fave 35          44.93714 7.496140 1.2670790 2.575014
2 Fairhope-select 50          43.65280 4.089667 0.5783662 1.162270
3         Ilam-TF 45          50.57911 6.726835 1.0027773 2.020965
4 Large-leaf-form 33          46.51091 5.729907 0.9974488 2.031737
5   TGMTC-Bigleaf 53          54.60170 4.554575 0.6256190 1.255396
6           UGA19 33          35.13091 3.013557 0.5245930 1.068561

   Pollen_Diamter_um groups
TGMTC-Bigleaf            54.60170      a
Ilam-TF                  50.57911      b
Large-leaf-form          46.51091      c
Dave-Fave                44.93714     cd
Fairhope-select          43.65280      d
UGA19                    35.13091      e

```