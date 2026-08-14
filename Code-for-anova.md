# Pollen diameter (accession-flower-pollen) here flower is a biological replicates

## Calculate Means

```
library(dplyr)

flower_mean <- pollen_diameter %>%
  group_by(Accession, Flower) %>%
  summarise(
    Mean_Diameter = mean(Pollen_Diamter_um, na.rm = TRUE),
    .groups = "drop"
  )

flower_mean
```
## Calculate SE
```
se1 <- flower_mean %>%
  group_by(Accession) %>%
  summarise(
    Mean = mean(Mean_Diameter),
    SD = sd(Mean_Diameter),
    SE = SD / sqrt(n()),
    N_flowers = n()
  )

se1
```
## ANOVA

```
model <- aov(Mean_Diameter ~ Accession, data = flower_mean)

summary(model)
```
```
TukeyHSD(model)
```
```
library(agricolae)

(HSD.test(model, "Accession", group = TRUE))
```
##

# for the following code i treat each pollen differently (i have corrected this and used above code
```
pollen_diameter$Accession=as.factor(pollen_diameter$Accession)
pollen_diameter$Flower=as.factor(pollen_diameter$Flower)
library(Rmisc)
library(agricolae)
pollen_d<- aov(Pollen_Diamter_um ~ Accession + Flower, data = pollen_diameter)
summary(pollen_d)
(p1=LSD.test(pollen_d, "Accession", p.adj = "none"))
(se1 <- summarySE(pollen_diameter, measurevar="Pollen_Diamter_um", groupvars=c("Accession")))
```
# Leaf traits 
```
library(Rmisc)
library(agricolae)

ploidy_leaf_trait$Accession=as.factor(ploidy_leaf_trait$Accession)
poly1<- aov(Leaf_Area_cmsq ~ Accession, data = ploidy_leaf_trait)
summary(poly1)
(p1=LSD.test(poly1, "Accession", p.adj = "none"))
(tukey<-HSD.test(poly1, "Accession"))
(se1 <- summarySE(ploidy_leaf_trait, measurevar="Leaf_Area_cmsq", groupvars=c("Accession")))

# leaf thickness (average)

poly2<- aov(Thickness_average_mm ~ Accession, data = ploidy_leaf_trait)
summary(poly2)
(p2=LSD.test(poly2, "Accession", p.adj = "none"))
(tukey<-HSD.test(poly2, "Accession"))
(se2 <- summarySE(ploidy_leaf_trait, measurevar="Thickness_average_mm", groupvars=c("Accession")))

#Leaf length

poly3<- aov(Leaf_length_cm ~ Accession, data = ploidy_leaf_trait)
summary(poly3)
(p3=LSD.test(poly3, "Accession", p.adj = "none"))
(tukey<-HSD.test(poly3, "Accession"))
(se3 <- summarySE(ploidy_leaf_trait, measurevar="Leaf_length_cm", groupvars=c("Accession")))

#Leaf width
poly4<- aov(Leaf_width_cm ~ Accession, data = ploidy_leaf_trait)
summary(poly4)
(p4=LSD.test(poly4, "Accession", p.adj = "none"))
(tukey<-HSD.test(poly4, "Accession"))
(se4 <- summarySE(ploidy_leaf_trait, measurevar="Leaf_width_cm", groupvars=c("Accession")))

poly5<- aov( Thickness_top_mm ~ Accession, data = ploidy_leaf_trait)
summary(poly5)
poly6<- aov(Thickness_mid_mm  ~ Accession, data = ploidy_leaf_trait)
summary(poly6)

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