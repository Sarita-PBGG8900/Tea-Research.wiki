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
rooting_p_lsd=LSD.test(aov_rp, "treatment",p.adj = "none")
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
aov_rr1 <- aov(root_rate ~ treatment+ plant_material+ replication, data = sydney)
summary(aov_rr1)
```


```
aov_lr <- aov(leaf_rate ~ treatment * plant_material+ replication, data = sydney)
summary(aov_lr)
```
```
aov_lr1 <- aov(leaf_rate ~ treatment+ plant_material+ replication, data = sydney)
summary(aov_lr1)
```
```
library(agricolae)
```
```
rooting_r_lsd=LSD.test(aov_rr, "treatment",p.adj = "none")
```
```
leaf_r_lsd=LSD.test(aov_lr, "treatment",p.adj = "none")
```
