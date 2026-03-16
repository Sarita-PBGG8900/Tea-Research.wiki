# Create the data frame 


```
root_p <- data.frame(
  treatment = c("light", "light", "light", "light", "light", "light", "light", "light", "light", "control", "control", "control", "control", "control", "control", "control", "control", "control"),
rooting_percentage = c(83.33,100,8.33,100,91.67,0,100,8.33,91.67,83.33,50,0,41.67,0,100,100,0,83.33),
replication =c(1,2,3,4,5,6,7,8,9,1,2,3,4,5,6,7,8,9))
```
```
root_p $treatment <- as.factor(root_p treatment)
```

```
aov_rp <- aov(rooting_percentage ~ treatment+replication, data = root_p)
summary(aov_rp)
```
```
 Df Sum Sq Mean Sq F value Pr(>F)
treatment    1    868   868.1   0.422  0.526
replication  1     21    20.8   0.010  0.921
Residuals   15  30844  2056.3               
```

```
rooting_p_lsd=LSD.test(aov_rp, "treatment",p.adj = "none")
```
```
$groups
        rooting_percentage groups
light             64.81444      a
control           50.92556      a
```

```
library(agricolae)
library(tidyr)
library(knitr)
library(kableExtra, warn.conflicts = F, quietly = T)
library(dplyr, warn.conflicts = F, quietly = T)
library(ggplot2)
```

```
options(contrasts=c("contr.sum", "contr.poly")) # zero-sum constraint
```
```
setwd("/Users/ugawoody/Desktop")
getwd()
sydney1<-read.csv("sydney.csv")
data("sydney1")
head(sydney,16)
```

```
sydney$treatment <- as.factor(sydney$treatment)
sydney$replication <- as.factor(sydney$replication)
sydney$plant_material <- as.factor(sydney$plant_material)
```

```
str(sydney)
```

```
library(Rmisc)
```

```
se1 <- summarySE(sydney1, measurevar="Rooting_rate", groupvars=c("treatment"))
se2 <- summarySE(sydney1, measurevar="Leaf_rate", groupvars=c("treatment"))
```

```
aov_rr <- aov(root_rate ~ treatment*plant_material+ replication, data = sydney)
summary(aov_rr)
```

```
  Df Sum Sq Mean Sq F value   Pr(>F)    
treatment                  1  71.35   71.35  88.225  < 2e-16 ***
plant_material             2 233.47  116.73 144.348  < 2e-16 ***
replication                2   0.07    0.04   0.044    0.957    
treatment:plant_material   2  34.72   17.36  21.465 3.94e-09 ***
Residuals                190 153.65    0.81                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
```


```
aov_rr1 <- aov(root_rate ~ treatment + plant_material+ replication, data = sydney)
summary(aov_rr1)
```

```
Df Sum Sq Mean Sq F value  Pr(>F)    
treatment        1  71.35   71.35  72.722 4.4e-15 ***
plant_material   2 233.47  116.73 118.984 < 2e-16 ***
replication      2   0.07    0.04   0.036   0.965    
Residuals      192 188.37    0.98                    
```

```
aov_lr <- aov(leaf_rate ~ treatment * plant_material+ replication, data = sydney)
summary(aov_lr)
```

```
                         Df Sum Sq Mean Sq F value   Pr(>F)    
treatment                  1   3.16   3.160  12.650 0.000474 ***
plant_material             2   7.55   3.775  15.114 8.11e-07 ***
replication                2   1.04   0.520   2.083 0.127444    
treatment:plant_material   2   3.62   1.809   7.242 0.000931 ***
Residuals                190  47.46   0.250                     
 
```

```
aov_lr1 <- aov(leaf_rate ~ treatment+ plant_material+ replication, data = sydney)
summary(aov_lr1)
```
```
          Df Sum Sq Mean Sq F value   Pr(>F)    
treatment        1   3.16   3.160  11.877 0.000698 ***
plant_material   2   7.55   3.775  14.191 1.79e-06 ***
replication      2   1.04   0.520   1.955 0.144311    
Residuals      192  51.08   0.266                     

```

```
library(agricolae)
```

```
rooting_r_lsd=LSD.test(aov_rr, "treatment",p.adj = "none")
```

```
$groups
        root_rate groups
light    3.194444      a
control  1.988889      b
```

```
leaf_r_lsd=LSD.test(aov_lr, "treatment",p.adj = "none")
```

```
$groups
        leaf_rate groups
control  1.300000      a
light    1.046296      b
```

```
(leaf_r_lsd=LSD.test(aov_lr1, "plant_material",p.adj = "none"))
```
```
$groups
   leaf_rate groups
p1  1.430556      a
p2  1.013889      b
p3  1.000000      b
```

```
(root_r_lsd=LSD.test(aov_rr1, "plant_material",p.adj = "none"))
```
```
$groups
   root_rate groups
p2  3.416667      a
p1  3.069444      b
p3  1.055556      c

```
# Molly Rooting P and survival P
```
molly$replication <- as.factor(molly$replication)
library(agricolae)
```


```
 aov_rp1 <- aov(rooting_percentage ~ treatment, data = molly)
summary(aov_rp1)
(rooting_p_lsd1=LSD.test(aov_rp1, "treatment",p.adj = "none"))
```

```
aov_sp <- aov(survival_percentage ~ treatment, data = molly)
summary(aov_sp)

(survival_p_lsd1=LSD.test(aov_sp, "treatment",p.adj = "none"))
```